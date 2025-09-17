# Chithum-Kaushalya
මෝඩයා
// Assets/Scripts/Card.cs
using System;
public enum Suit { Clubs = 0, Diamonds = 1, Hearts = 2, Spades = 3 }
public enum Rank {
    Two = 2, Three, Four, Five, Six, Seven, Eight, Nine, Ten,
    Jack = 11, Queen = 12, King = 13, Ace = 14
}

[Serializable]
public struct Card {
    public Suit suit;
    public Rank rank;

    public Card(Suit s, Rank r) { suit = s; rank = r; }
    public override string ToString() => $"{rank} of {suit}";
}
// Assets/Scripts/MirrorCardSerializer.cs
using Mirror;
using System;

public static class MirrorCardSerializer {
    public static void WriteCard(this NetworkWriter writer, Card card) {
        writer.WriteInt32((int)card.suit);
        writer.WriteInt32((int)card.rank);
    }

    public static Card ReadCard(this NetworkReader reader) {
        Suit s = (Suit)reader.ReadInt32();
        Rank r = (Rank)reader.ReadInt32();
        return new Card(s, r);
    }
}

// Register on Awake (call NetworkWriterExtensions?) - We'll register in NetworkManager script below.
// Assets/Scripts/Deck.cs
using System.Collections.Generic;

public class Deck {
    private Stack<Card> stack;

    public Deck(bool standard52 = true) {
        var list = new List<Card>();
        if (standard52) {
            foreach (Suit s in (Suit[])System.Enum.GetValues(typeof(Suit))) {
                for (int r = 2; r <= 14; r++) {
                    list.Add(new Card(s, (Rank)r));
                }
            }
        }
        Shuffle(list);
        stack = new Stack<Card>(list);
    }

    void Shuffle(List<Card> list) {
        var rnd = new System.Random();
        for (int i = list.Count - 1; i > 0; i--) {
            int j = rnd.Next(i + 1);
            var tmp = list[i]; list[i] = list[j]; list[j] = tmp;
        }
    }

    public bool HasCards() => stack.Count > 0;
    public Card Draw() => stack.Pop();
    public int Count => stack.Count;
}
// Assets/Scripts/PlayerState.cs
using System.Collections.Generic;
using Mirror;

public class PlayerState {
    public int playerIndex;
    public string playerName;
    public List<Card> hand = new List<Card>();
    public List<Card> collected = new List<Card>();
    public bool finished = false;
}
// Assets/Scripts/GameManagerNetwork.cs
using System.Collections.Generic;
using UnityEngine;
using Mirror;

public class GameManagerNetwork : NetworkBehaviour {
    public static GameManagerNetwork Instance;

    [Header("Game settings")]
    public int minPlayers = 4;
    public int maxPlayers = 10;

    // synced lists for UI purposes (simple prototype)
    public SyncListString playerNames = new SyncListString();

    // internal
    private Deck deck;
    private List<PlayerState> players = new List<PlayerState>();
    private int currentLeader = 0;
    private List<(int playerIndex, Card card)> currentTrick = new List<(int, Card)>();

    void Awake() {
        Instance = this;
        // register custom serializer
        NetworkWriterExtensions.Register<Card>( (w, c) => w.WriteInt32((int)c.suit); w.WriteInt32((int)c.rank));
        NetworkReaderExtensions.Register<Card>( r => new Card((Suit)r.ReadInt32(), (Rank)r.ReadInt32()) );
    }

    #region Host-only Start
    [Server]
    public void HostStartGame() {
        if (playerNames.Count < minPlayers) {
            Debug.LogWarning("Not enough players");
            return;
        }

        SetupPlayers();
        deck = new Deck();
        DealAll();
        // Choose starter by spinner handled in UI -> call SetStarter on server
        RpcHandsUpdated(); // update clients UI
    }

    [Server]
    void SetupPlayers() {
        players.Clear();
        for (int i = 0; i < playerNames.Count; i++) {
            players.Add(new PlayerState {
                playerIndex = i,
                playerName = playerNames[i]
            });
        }
    }

    [Server]
    void DealAll() {
        int pi = 0;
        while (deck.HasCards()) {
            var c = deck.Draw();
            players[pi].hand.Add(c);
            pi = (pi + 1) % players.Count;
        }
    }
    #endregion

    // Called from client -> command to tell server they want to play a card
    [Command]
    public void CmdPlayCard(int playerIdx, int handIndex) {
        if (playerIdx < 0 || playerIdx >= players.Count) return;
        var ps = players[playerIdx];
        if (ps.finished) return;

        // Validate turn & follow-suit rule
        if (!IsAllowedToPlay(playerIdx, out string reason)) {
            // optionally send client message (RPC)
            return;
        }

        Card played = ps.hand[handIndex];
        // If must-follow-suit logic
        if (currentTrick.Count > 0) {
            Suit lead = currentTrick[0].card.suit;
            if (HasSuit(ps, lead) && played.suit != lead) {
                // invalid play - reject
                return;
            }
        }

        ps.hand.RemoveAt(handIndex);
        currentTrick.Add((playerIdx, played));
        RpcCardPlayed(playerIdx, played);

        // if trick complete
        if (currentTrick.Count == players.Count) {
            ResolveTrick();
        }
    }

    bool HasSuit(PlayerState ps, Suit s) {
        foreach (var c in ps.hand) if (c.suit == s) return true;
        return false;
    }

    bool IsAllowedToPlay(int playerIdx, out string reason) {
        reason = "";
        // Basic check: turn order rotates from currentLeader
        int next = (currentLeader + currentTrick.Count) % players.Count;
        if (playerIdx != next) {
            reason = "Not your turn";
            return false;
        }
        return true;
    }

    [Server]
    void ResolveTrick() {
        if (currentTrick.Count == 0) return;
        Suit lead = currentTrick[0].card.suit;
        int winner = currentTrick[0].playerIndex;
        Card winCard = currentTrick[0].card;

        foreach (var e in currentTrick) {
            if (e.card.suit == lead && (int)e.card.rank > (int)winCard.rank) {
                winCard = e.card; winner = e.playerIndex;
            }
        }

        // winner collects
        var ws = players[winner];
        foreach (var e in currentTrick) ws.collected.Add(e.card);

        currentTrick.Clear();
        currentLeader = winner;

        // check finish
        for (int i = 0; i < players.Count; i++) {
            if (!players[i].finished && players[i].hand.Count == 0) {
                players[i].finished = true;
                // broadcast finishing
                RpcPlayerFinished(i);
            }
        }

        int notFinished = 0;
        foreach (var p in players) if (!p.finished) notFinished++;
        if (notFinished <= 1) {
            EndGame();
            return;
        }

        RpcTrickResolved(winner, winCard);
    }

    [Server]
    void EndGame() {
        RpcGameEnded();
    }

    #region RPCs (clients)
    [ClientRpc]
    void RpcHandsUpdated() {
        UIManager.Instance.RefreshHands(); // client-side UI update
    }

    [ClientRpc]
    void RpcCardPlayed(int playerIndex, Card card) {
        UIManager.Instance.OnCardPlayedRemote(playerIndex, card);
    }

    [ClientRpc]
    void RpcTrickResolved(int winner, Card winCard) {
        UIManager.Instance.OnTrickResolved(winner, winCard);
    }

    [ClientRpc]
    void RpcPlayerFinished(int playerIndex) {
        UIManager.Instance.OnPlayerFinished(playerIndex);
    }

    [ClientRpc]
    void RpcGameEnded() {
        UIManager.Instance.OnGameEnded();
    }
    #endregion
}
// Assets/Scripts/UIManager.cs
using UnityEngine;
using UnityEngine.UI;
using System.Collections.Generic;

public class UIManager : MonoBehaviour {
    public static UIManager Instance;

    [Header("UI refs")]
    public Transform handContainer; // where player's cards appear
    public GameObject cardButtonPrefab; // prefab with Button + Image + script
    public Text statusText;
    public Text poweredByText;

    void Awake() { Instance = this; }

    public void RefreshHands() {
        // Clear & re-render local player's hand
        // In prototype we assume local player index 0; real impl fetches player index from network identity
    }

    public void OnCardPlayedRemote(int playerIndex, Card card) {
        // show card animation in trick area
    }

    public void OnTrickResolved(int winnerIndex, Card winCard) {
        statusText.text = $"Trick won by {GameManagerNetwork.Instance.playerNames[winnerIndex]} ({winCard})";
    }

    public void OnPlayerFinished(int playerIndex) {
        statusText.text = $"{GameManagerNetwork.Instance.playerNames[playerIndex]} finished!";
    }

    public void OnGameEnded() {
        statusText.text = "Game Ended";
    }

    // Change background at runtime
    public void SetBackground(Sprite bgSprite) {
        var bg = GameObject.FindWithTag("GameBackground")?.GetComponent<UnityEngine.UI.Image>();
        if (bg != null) bg.sprite = bgSprite;
    }

    public void SetPoweredBy(string txt) {
        if (poweredByText != null) poweredByText.text = txt;
    }
}
// Assets/Scripts/SpinnerController.cs
using UnityEngine;
using UnityEngine.UI;
using System.Collections;

public class SpinnerController : MonoBehaviour {
    public RectTransform wheel;
    public float spinDuration = 3f;
    public AnimationCurve spinCurve;
    public string resultPlayerName;

    public void StartSpin() {
        StartCoroutine(SpinRoutine());
    }

    IEnumerator SpinRoutine() {
        float t = 0f;
        float start = wheel.eulerAngles.z;
        // pick random player slice
        int playerCount = GameManagerNetwork.Instance.playerNames.Count;
        int selectedIndex = Random.Range(0, playerCount);
        float targetAngle = 360f * 3 + (360f / playerCount) * selectedIndex; // 3 full turns + slice
        while (t < spinDuration) {
            t += Time.deltaTime;
            float frac = spinCurve.Evaluate(t / spinDuration);
            float z = Mathf.Lerp(start, -targetAngle, frac);
            wheel.eulerAngles = new Vector3(0,0,z);
            yield return null;
        }
        // report to server: set starter
        CmdSetStarter(selectedIndex);
        resultPlayerName = GameManagerNetwork.Instance.playerNames[selectedIndex];
    }

    // For simplicity spinner calls server via GameManagerNetwork (host)
    void CmdSetStarter(int idx) {
        // assumption: host runs spinner. For client spinner, call Command to server to set starter.
        if (NetworkClient.active && !NetworkServer.active) {
            // send to host (you'd implement a Command in a player script)
        } else {
            // host direct:
            GameManagerNetwork.Instance.GetType().GetMethod("SetStarter", System.Reflection.BindingFlags.NonPublic | System.Reflection.BindingFlags.Instance)?.Invoke(GameManagerNetwork.Instance, new object[] { idx });
        }
    }
}
// Assets/Scripts/PlayerNetwork.cs
using Mirror;
using UnityEngine;

public class PlayerNetwork : NetworkBehaviour {
    [SyncVar] public int playerIndex = -1;
    [SyncVar] public string playerName = "Player";

    public override void OnStartClient() {
        base.OnStartClient();
        // inform server of joining (server assigns index & name)
        if (isLocalPlayer) {
            CmdRequestJoin("Player" + Random.Range(1000,9999));
        }
    }

    [Command]
    public void CmdRequestJoin(string name) {
        // Server side: add to GameManagerNetwork list
        var gm = GameManagerNetwork.Instance;
        gm.playerNames.Add(name);
        playerIndex = gm.playerNames.Count - 1;
        playerName = name;
    }

    [Command]
    public void CmdPlayCardOnServer(int handIndex) {
        GameManagerNetwork.Instance.CmdPlayCard(playerIndex, handIndex);
    }

    [Command]
    public void CmdSetPlayerName(string newName) {
        playerName = newName;
        if (GameManagerNetwork.Instance != null) {
            if (playerIndex >= 0 && playerIndex < GameManagerNetwork.Instance.playerNames.Count)
                GameManagerNetwork.Instance.playerNames[playerIndex] = newName;
        }
    }
}
public void OnBackgroundSelected(string spriteName) {
    Sprite s = Resources.Load<Sprite>($"Backgrounds/{spriteName}");
    if (s != null) UIManager.Instance.SetBackground(s);
}
// fade background
Image bg = GameObject.FindWithTag("GameBackground").GetComponent<Image>();
bg.DOFade(0, 0.5f).OnComplete(()=> {
    bg.sprite = newSprite;
    bg.DOFade(1, 0.5f);
});
