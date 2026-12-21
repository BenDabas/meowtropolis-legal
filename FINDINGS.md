# What actually leaves the phone

Written 2026-09-02 by reading the code, not by assuming. **Updated 2026-09-25** for Friends, the
friend-online push, the friend link, the live seated modes and two new analytics events, read against
Meowtropolis main at **71c63f66** (2026-09-25 06:13). Every claim below names the file it came
from, so it can be re-checked when the code changes. **Sections 2.6, 10 (items 1 and 4) and 12 were
brought level on 2026-09-25 with the analytics server deployed at 07:00 that day (Meowtropolis
b310a915)**, read from that code and checked against the live function. **Section 13 (account deletion) and
the deletion answers in 12 were added on 2026-09-25 for a flow that is BUILT BUT NOT DEPLOYED**: the policy
text that describes it must not go live before the server deploy and an APK with the button. This is the evidence the privacy policy in
index.html is built on; if the code changes, change this file first and the policy second.

Sources read (2026-09-02): Runtime/Meta/Analytics.cs, OnlineRuns.cs, OnlineBoards.cs, OnlineNames.cs,
PlayerIdentity.cs, PlayerProfile.cs, ProfileStore.cs, Accounts.cs, PlayGamesLink.cs,
GameNotifications.cs, Runtime/Net/DuelNet.cs, DuelSession.cs, DuelLink.cs, QuickMatch.cs,
DuelRoom.cs, Runtime/Store/Billing.cs, CoinPurchases.cs, CoinPacks.cs, Iap/GooglePlayBilling.cs,
Server/handler.js, firestore-store.js, vocabulary.js, index.js, server.js, README.md,
Packages/manifest.json, ProjectSettings/ProjectSettings.asset.

Sources added (2026-09-25): Runtime/Meta/Friends.cs, FriendsPush.cs, MatchHealth.cs, Analytics.cs
(again), Runtime/Net/FriendsUgs.cs, FriendsRunner.cs, FriendLinks.cs, FriendsProbe.cs, NetProbe.cs,
OnlineNoticeboard.cs, ArenaQueue.cs, DuelNet.cs and DuelSession.cs (again),
Runtime/UI/GameUi.FriendsParty.cs, GameUi.FriendsWide.cs, Assets/Plugins/Android/MeowPush.java,
MeowPushService.java, MeowPush.androidlib/AndroidManifest.xml,
FriendLinkManifest.androidlib/AndroidManifest.xml, mainTemplate.gradle, server-push/handler.js,
store.js, fcm.js, ugs.js, index.js, firebase.json, package.json, server-friend-link/firebase.json,
public/index.html, docs/FRIENDS.md, FRIENDS-DESIGN.md, FRIENDS-PUSH.md, HANDOFF-2026-09-25.md.

---

## 1. The destinations, and nothing else

Every byte that leaves the phone goes to one of these. The scores function, Unity, Play Games and
Play Billing were the whole list on 2026-09-02; the push function and Firebase Cloud Messaging are
new on 2026-09-25, and Unity now also runs Friends.

| Destination | Who runs it | What for |
|---|---|---|
| https://europe-west1-memora-bf520.cloudfunctions.net/scores | Ben own Google Cloud function, Firestore behind it, EU (europe-west1) | leaderboards, ghost runs, name registry, the game own analytics |
| https://europe-west1-memora-bf520.cloudfunctions.net/push | Ben own Google Cloud function (codebase meowtropolis-push), a separate **named** Firestore database "meowtropolis" behind it | friend-online pushes, and the friend-code lookup behind friend links (section 9) |
| Unity Gaming Services (Authentication incl. Player Names, Lobby, Relay, **Friends**) | Unity Technologies | the account, the friend code, the rooms and connections for every live mode, the friends list, presence and friend messages |
| Google Play Games | Google | signing the player in on Android |
| Google Play Billing | Google | buying coin packs |
| Firebase Cloud Messaging | Google | Android only: minting the phone's notification token and delivering the push |

**Still no ad, attribution, crash-reporting or analytics SDK.** Packages/manifest.json adds exactly
one Unity service since 2026-09-02, com.unity.services.friends 1.2.0 (beside authentication, core,
lobby, relay). Assets/Plugins/Android/mainTemplate.gradle adds exactly one Google library,
com.google.firebase:firebase-messaging 24.1.2 - not the Firebase Unity SDK and not Firebase Analytics
(grep of mainTemplate.gradle for "firebase|analytics" returns that one line). The entry
com.unity.modules.unityanalytics is still the legacy built-in module, and nothing calls it.

Grepping Runtime/ for UnityWebRequest now returns eight files (at 71c63f66). Four are the scores function as before
(Analytics.cs, OnlineRuns.cs, OnlineBoards.cs, OnlineNames.cs). FriendsPush.cs and FriendLinks.cs are
the push function. NetProbe.cs is a diagnostics probe that does nothing unless a file named
netprobe.txt is placed in the app's storage by hand, and then reads the scores board with the literal
player id "netprobe". GameUi.cs matches only in a comment. The only literal URLs in Runtime/ and
Plugins/ are the two function base URLs above.

**Uncertain:** what Google's firebase-messaging library itself sends to Google in order to mint and
refresh a token (it registers a Firebase installation). That is inside Google's library and not
visible in this code.

The daily reminders are still scheduled locally on the device (GameNotifications.cs, Unity mobile
notifications package); nothing about them is sent anywhere. **The friend-online alert is different:
it is a real push service, section 9.**

---

## 2. Meowtropolis own server

Firebase project memora-bf520, Firestore, region europe-west1 (Belgium). Confirmed in
OnlineRuns.DefaultBaseUrl and Server/README.md. The game holds no database credentials and never
touches Firestore directly; the rules are "allow read, write: if false" for every client (README,
checked in console 2026-08-29). Everything goes through the HTTP routes.

**Added 2026-09-25, from docs/FRIENDS-PUSH.md and HANDOFF-2026-09-25.md, not from code:** Memora's own
backup script (scripts/snapshot-firestore-json.mjs, in the Memora repo) walks every collection of this
project's `(default)` database, which holds the meowtropolis_* collections above, into a file Memora
commits to git. Memora's last backup (2026-08-24) held no game documents, so nothing has leaked; the
next run would include them. The push data was put in a named database for exactly this reason. Ben
plans to move the game to its own Firebase project, which ends it.

### 2.1 A finished match - POST /runs

Sent as the results screen appears, once per match, at most one per 20 seconds per player, only if
the final mass is 50 or more (handler.js MIN_FINAL_MASS, UPLOAD_COOLDOWN_SECONDS). Built in
OnlineRuns.Upload. Fields:

- playerId - the id from the save file (see section 6)
- name - the display name
- arenaId, catId - slugs the game minted
- curve - 25 numbers, the mass of the cat sampled through the match
- abilityIds (up to 8), abilityCasts - which skills were equipped and how often each was cast
- skill, aggression, castEagerness, recklessness, roam, orbit, castPhase - seven 0..1 numbers
  describing how this player moved and fought, so the recorded run can be replayed as a believable
  opponent
- tier, wins, rating - rank badge step, lifetime wins, this map rating

Stored in collection meowtropolis_runs, document id <playerId>_<slot>, plus a server-added "at"
(upload time in ms). **Five slots per player, rotating** - the sixth upload overwrites the first
(firestore-store.js put; SLOTS_PER_PLAYER = 5 is in handler.js:49).

The server rebuilds every field against a closed schema and **drops anything it does not
recognise** (handler.js validate). It refuses names outside the allowed set, unknown arenas and
malformed curves.

### 2.2 The arena record board - written from the same upload

meowtropolis_best_<arenaId>, one document per player per arena: playerId, name, catId, arenaId,
tier, wins, rating, mass, at. Mass only ever rises; rating is overwritten every time. Read back by
GET /top.

### 2.3 The duel ladder - POST /duel

Posted after a 1v1 that had a result (OnlineBoards.PublishDuel): playerId, name, catId, rating,
wins, losses, bestStreak, tier, plus server-added at. Collection meowtropolis_duel, one document
per player, **overwritten** each time - a standing, not a history.

### 2.4 The name registry - GET /name, POST /name, and opportunistic claims

meowtropolis_names, one document per claimed name, id = the name lower-cased, holding playerId,
name, at. Written when a player claims a name on the rename screen (OnlineNames.Claim) and also
silently on every run and duel upload for anybody who has not claimed yet (handler.js,
store.claimName). A rename releases the old name if the player owned it (releaseName).

This is the one table that maps **name -> playerId**, which is what makes a deletion request
answerable from a name alone.

### 2.5 Reads - the player id travels in the URL

- GET /runs?arena=...&count=...&mine=<playerId>   (OnlineRuns.Fetch)
- GET /top?arena=...&count=...&mine=<playerId>&as=<display name>   (OnlineBoards.FetchArena)
- GET /duel?count=...&mine=<playerId>&as=<display name>   (OnlineBoards.FetchDuel)
- GET /name?name=<typed name>&mine=<playerId>   (OnlineNames.Check)

Worth knowing: the id and the name therefore appear in **query strings**, so they will be present
in Google Cloud own request logs for the function - infrastructure logging outside this codebase
control. The app own code logs no IP address and stores none.

**Nothing the server returns carries anybody player id.** /runs and /top return a boolean "yours"
flag instead, which tells the caller only what the caller already told the server (handler.js, GET
routes). So one player can never learn another player id.

### 2.6 Analytics - POST /events

Analytics.cs. Batched, written to a disk outbox first, sent at app open, match end, match quit and
after an online match's match_health; kept and retried if the send fails, **except** a batch the
server refuses as malformed (HTTP 400), which the client discards and never resends (Analytics.Flush);
bounded at 500 held events. Batch body is
{playerId, events:[...]}. Every event carries t (unix seconds) and seq (a per-install counter).

| Event | Fields |
|---|---|
| app_open | app version, matches played so far, coin balance; from 0.3.48 on Android `notif` (1/0: whether the phone allows the game's notifications) |
| match_start | arena, cat, equipped skills and their levels, mode (online/bots), matches played; from 0.3.48, on a SOLO run leg only (Analytics.RunLeg): `run` (the run's number on this save), `run_leg` (which leg, 1-based), `run_legs` (the run's length), `stage` (the leg's special stage, a fixed slug: snake, mice) |
| match_end | arena, cat, skills, mode, mass, tier, place, rivals, kills, coins earned, stars, duration in whole seconds, end reason, matches played, coin balance; from 0.3.48, on a SOLO run leg only, the run-leg fields as match_start, and on a special stage `won` (1/0) and, for THE GIANT SNAKE, `beads` left and `beads_start` |
| match_quit | arena, cat, mode, mass, tier, duration; from 0.3.48, on a SOLO run leg only, the same run-leg fields as match_start |
| purchase | kind (cat, skill, level, coinpack), item id, price in coins, resulting balance, amount |
| claim | kind (gift, mission, achievement), id, amount, resulting balance |
| tutorial | which step was completed |
| notification_open | which reminder was tapped: the deep-link slug the notification carried, as `target` (GameUi.cs), and from 0.3.48 its slot as `id` (tonight, tomorrow, day-two, cup, lapse-3/7/14/30) (GameNotifications.UnpackIntent). Refused by the server until 2026-09-25, stored since |
| notif_ask (from 0.3.48; server accepts it from 2026-11-15) | asking about reminders (Analytics.NotificationAsk): `kind` = card_shown, card_yes, card_later (the game's own card), system_allowed, system_denied, system_skipped (the phone's dialog), settings_open (the card's OPEN SETTINGS once Android stopped asking); `id` = which ask: home, gift, friends, card, card2 (Android's second and last showing), again, settings. No free text, no token, nothing about another player. Same event documents and stats rollup (`nt`) that DELETE ACCOUNT already erases. Covered by "How the game is used" (new row) |
| match_health (sent since 2026-09-20, **stored since 2026-09-25**) | ONLINE-mode matches only, of 5 s and 30 frames or more (MatchHealth.cs): arena, live or bots, **device model, OS version string, GPU name, RAM in MB, CPU core count** (SystemInfo.deviceModel, operatingSystem, graphicsDeviceName, systemMemorySize, processorCount), frame-rate median and 5th percentile (overall and while refereeing), network silences (count, worst, total), reconnects, refereeing time, whether the referee changed, snapshot counts and timing, stranded/alone/reached the whistle, seats, queue window, wire version, duration |
| item (sent since 2026-09-05, **stored since 2026-09-25**) | which belt item was used in a match (`id`) and on which leg of the run (`leg`) (MatchController.cs:290, Prowl.Leg) |
| friend (from 0.3.48; server accepts it since 2026-11-14) | the friends feature, as counts only (Analytics.Friend, FriendsUgs.cs): `kind` = request (to a real player), bot_request, made (this phone accepted a request), share (the invite went to the share sheet), copy (the friend code was copied), count (how many friends the player has, in `amount`, sent when it changes and once a day); `screen` = where a request or share came from, a fixed slug (code, link, match, accept / friends, results). **No other player's id, name or friend code, and not the player's own code.** Folded into the player's stats rollup (`fr`), so DELETE ACCOUNT's stats erase already removes it. Covered by the policy's "How the game is used" (what happens in the game, no free text); no policy change needed |
| run_end (from 0.3.48; server accepts it since 2026-11-14) | a SOLO run ended (Analytics.RunEnd, called from Prowl.Bank): `run` (its number on this save), `legs` (legs finished), `run_legs` (the run's length), `kind` (how it ended, a fixed slug: finished, lives, quit, end, take), `boss` (won / lost, when the run reached it), `step` (the bonus step the pot was paid at), `coins` (what was paid), `amount` (the pot), `lives_start` and `lives` (0 when the server's lives are off), `mass` and `kills` (the run's totals), `matches` (matches played), and `stage` / `stage_leg` (the run's special stage and its leg). Gameplay numbers and fixed slugs only: **no other player's id or name, no free text.** Stored in the same meowtropolis_events documents and folded into the player's stats rollup (`ru`), both of which DELETE ACCOUNT already erases (account-store.js eraseScores: events by playerId, the stats player document). Policy: a new row "A solo run ends", and the match rows say which match of a run it was |

match_health's device fields describe a kind of handset: no device id, serial, IMEI or Android id is
read (grep of Runtime/ for them still returns nothing). **The OS string includes the maker's firmware
build number** (Android's SystemInfo.operatingSystem reads like "Android OS 13 / API-33
(TP1A.220624.014/A725FXXU6FWB1)"): a version shared by every phone of that model on that firmware, not
an identifier of one phone, but more specific than "Android 13", and the policy says so. The client's
slug filter strips the spaces, brackets and slashes before sending (Analytics.EventBuilder.Str), so
what is stored reads like "AndroidOS13API-33TP1A.220624.014A725FXXU6FWB1", "samsungSM-A725F",
"AdrenoTM618".

Stored in meowtropolis_events, one document per batch, auto-id, plus at.

**There is no GET route for events and never was** (handler.js, README). Nothing can read this back
over HTTP; it is read in the Firebase console behind Ben Google account.

Strings are sanitised on the client to a slug alphabet before they are even built into JSON
(Analytics.EventBuilder.Str), and re-validated field by field on the server against
EVENT_STRING_FIELDS / EVENT_INT_FIELDS. device, os and gpu have their own server list (EVENT_DEVICE_FIELDS:
96 characters of letters, digits, space and ._()/+,:;=?!#$%&*@[]{}|~^-); a value outside it drops that
field, not the batch. **There is no free-text field anywhere in the analytics schema.**

**Since 2026-09-25 an unknown event NAME is skipped, not refused** (handler.js EVENT_NAMES): it stores
nothing and the rest of its batch is stored. Before that, one unknown name refused the whole batch,
which the client then discarded (section 10, items 1 and 4).

### 2.7 What is downloaded from the server

Other players runs (name, arena, cat, 25-number curve, skills, behaviour numbers) and board rows
(rank, name, cat, mass, rating, tier, wins). Those names are shown in the game. No ids.

### 2.8 Retention - the honest answer

**The code sets no retention period and no automatic deletion, anywhere.** There is no Firestore
TTL policy (firebase.json deliberately has no firestore section at all - README explains why), no
cron, no expiry field. What actually happens:

- runs: capped at 5 per player, older ones overwritten by newer ones, kept indefinitely otherwise
- arena record rows: one per player per arena, kept indefinitely; deleted only if the mass is above
  what the re-paced arena can still produce (purgeBestAbove)
- duel rows and name rows: one per player, kept indefinitely, overwritten in place
- analytics batches: appended, **never overwritten, never deleted by any code**

So the policy must say: kept until we delete it, and deletion happens on request or when it is
cleared by hand. Anything else would be invented.

---

## 3. Unity Gaming Services

Accounts.EnsureAsync() is called at launch for **every player**, from MatchController line 742 -
not only for players who press 1v1.

- **Authentication**: SignInAnonymouslyAsync(). Unity mints an anonymous account and caches its
  token per install. The Unity account id is stored back into the local save as BoundAccountId only
  once Play Games links successfully (Accounts.RecordBinding). This id is **never** sent to
  Meowtropolis own scores server. **Changed 2026-09-24/25:** it is now the key of everything in
  sections 8 and 9, it is sent (as the verified `sub` of the UGS access token) to the push function,
  and the account's **Player Name is set to the friend code** (FriendsUgs.EnsureCodeAsync,
  UpdatePlayerNameAsync) - e.g. "K7M2QX9A#16522", where the #number is Unity's.
- **Lobby**: used for the 1v1 room. The room holds the Relay join code and the city seed
  (DuelNet.HostAsync). Friend rooms are private; quick-match rooms are public under the fixed name
  "quickduel" (DuelRoom.cs) so two strangers can find each other. **Since 2026-09-15 also the meeting
  list for the live seated modes** - ONLINE (8 seats), Catball and Cats vs Dogs (6) - see 3.1.
- **Relay**: carries the match traffic between the phones, DTLS where Relay offers it, the first
  endpoint otherwise (DuelNet.ToServerData, ArenaQueue.ToServerData: "DTLS where it is offered, the
  first endpoint otherwise"). **Uncertain:** whether that fallback endpoint is unencrypted; the code
  does not say and it has not been observed.
- **Friends** (new 2026-09-24): relationships, requests, blocks, presence and friend messages. Section 8.

**What crosses between two players during a 1v1** (DuelSession.SendHello, DuelIntro): protocol
version, the eat rule, duel rating, cat id, **the display name**, up to three skill ids with levels -
then positions, inputs, eaten-object indices and match events. **Stale on 2026-09-02, corrected
2026-09-25:** the name has been in the hello since wire version 6 (commit a86acffd, 2026-09-02, "Two
households played a 1v1 and both fought a bot called Rival"); DuelIntro.Name's own comment records the
reversal. The save-file player id is still not sent. The opponent's **UGS player id** is read from the
shared lobby (DuelNet.LearnPeerAsync, PeerPlayerId) - every lobby member can see every other member's
Player.Id, that is how Lobby works - and is kept past the match for "recently played" (section 8.4).

### 3.1 The live seated modes - what goes into the Unity lobby (ArenaQueue.cs)

Per player, member-visible (only phones in the same list can read it): `name` (the display name),
`cat`, and for ONLINE also `kit` (equipped skill ids and levels), `rank` (rank points) and `fit` (a
number from DeviceFitness: how well this phone could referee, derived from hardware and a
self-measurement). Per list, **public** (readable by any phone querying lobbies): a protocol `tag`, the
host's **UGS player id** (`host`, indexed S2, so a lone host can say "any list but mine"), the list's
birth time and the host's **UTC offset in minutes + 720** (`tz`, indexed N2, so nearby players are
tried first). Member-visible per list: relay code, seed, roster, deadline, arena. The seat's UGS id is
kept for "recently played" and the results screen's ADD (ArenaQueue.Seat.PlayerId: "Never shown to
anyone").

OnlineNoticeboard.cs writes referee claims (seat numbers and relay codes) into the same lobby during a
match: technical, nothing about the person.

Unity retention of the account, lobby, relay and friends data is Unity, and nothing in this codebase
can state it. Project id cb47c491-3f7e-4db6-9fa5-25889ec17ca1, organisation bendabas1
(ProjectSettings.asset).

## 4. Google Play Games (Android only, new today)

PlayGamesLink.ServerAuthCodeAsync() runs at launch, silently, after the anonymous Unity sign-in. It
calls PlayGamesPlatform.Authenticate and then RequestServerSideAccess(false, ...), which returns a
**short-lived server authorisation code**. That code is handed to
AuthenticationService.LinkWithGooglePlayGamesAsync (Accounts.TryLinkPlayGamesAsync).

Three things this means, all verified in code:

- A real Google identity is now involved: Google knows the player launched the game, and Unity
  holds a link between its account and that Play Games account.
- **The game itself never receives or stores the Google account name, email, or Play Games id.**
  It receives one auth code and passes it straight to Unity. Grep confirms no other Play Games call.
- Every failure path is silent and harmless: no Play Games account, declined, offline, broken Play
  services, or a 20-second timeout all return null and the game carries on locally.

Not in the picture on iOS - PlayGamesLink.Available is Android-only.

## 5. Google Play Billing (the coin store, new today)

Runtime/Store/. Six consumable coin packs, $0.99 to $19.99 (CoinPacks.All).

- The purchase itself is entirely Google: launchBillingFlow (GooglePlayBilling.cs). **The game
  never sees, handles or stores a card number, an address or any payment detail.**
- One thing the game does hand Google: setObfuscatedAccountId(CoinPurchases.ObfuscatedAccountId())
  - the first 16 bytes of SHA-256("meow:" + playerKey) as hex. It ties purchases to the account
  without giving Google the key itself.
- The receipt is filed **on the phone only**, in coin-purchases.json: order id, product id, pack id,
  coins, purchase token, purchase time, and the sandbox/credited/consumed/verified flags. Verified
  is always false - **there is no receipt-verification route on the server and no code anywhere
  uploads a receipt.**
- The only thing that leaves the phone about a purchase is one analytics event: purchase with kind
  coinpack, the pack id, the coins granted and the resulting balance (CoinPurchases.Credit). No
  price, no order id, no token.

## 6. How a player is identified - the brief claim, re-checked

**Mostly true, with one exception the brief did not mention.**

PlayerIdentity.Ensure() mints Guid.NewGuid().ToString("N") into the save file on first launch. No
advertising id, no hardware id, no IMEI, no Android id - grep finds none of them anywhere in
Runtime/. Uninstalling deletes the save file and genuinely breaks the link. The class comment
saying so is still accurate on this point.

The exception: **the player can replace that id by hand.** GameUi.OnPairSavePressed writes an
8-character typed pairing code straight into ProfileStore.Current.PlayerId, so two phones can share
one identity. So the id is "random unless the player chose to pair devices, in which case it is the
short code they typed on both". (It is also currently broken - see section 10.)

Accounts.AdoptKey can also change the id, but its only caller path is disabled today: the "already
linked to another account" case deliberately stays on the local key until a server-side merge route
exists.

**Since 2026-09-24 there are two more identifiers, and neither is the save-file id** (re-checked
2026-09-25: OnPairSavePressed still writes the typed code into PlayerId, GameUi.cs:8956):

- **The UGS player id** - Unity's id for the anonymous account. The key of the friends list, of
  presence, of friend messages, of the push records and of the friend-code table. It does not survive a
  reinstall or a new phone (FRIENDS-DESIGN.md names this as a known gap; the Play Games link is the
  planned fix).
- **The friend code** - 8 characters from PlayerIdentity's unambiguous alphabet, drawn with
  UnityEngine.Random (PlayerIdentity.NewPairCode), stored in the phone's friends.json, set as the Unity
  Player Name (Unity appends #number), and claimed on the push function for friend links (section 9.3).
  Random; not derived from the player, the device or the save-file id.

## 7. Names - the brief second claim, re-checked

**Half true, and the stale half is in the very comment the brief points at.**

PlayerIdentity class comment says "The name is generated, not typed" and calls a free text field a
moderation problem. That comment is now **out of date**: further down the same file, TrySetName /
Reject accept typed names, and Server/vocabulary.js has a matching rejectTypedName. Ben asked for it
on 2026-08-18.

What a typed name may be, enforced identically on both sides:

- 3 to 14 characters, ASCII letters and digits only - no spaces, no punctuation, no Unicode
  lookalikes, no direction overrides
- must contain at least one letter
- checked against a 50-word blocklist after leetspeak folding (5H1T becomes shit), matched as
  substrings

The generated two-word cat name (32 adjectives x 32 nouns) is still the default and is always
accepted. Names are unique since 2026-09-02: the registry in section 2.4 decides.

So the policy has to say plainly that **the name is public** - it appears on other players
leaderboards and on recorded ghost opponents - and that a player who types their real name into it
has published it. Names are never checked against anything but the blocklist.

**Where else the name goes, as of 2026-09-25:** to the opponent in a 1v1 (section 3), to every phone in
a live seated list (3.1), into Unity Friends presence for friends to see (8.2), and into the other
players' "recently played" lists on their own phones (8.4). Incoming names pass through
PlayerIdentity.FromWire on arrival. The share-sheet message and the friend link carry **no name**
(8.1, 9.3).

## 8. Friends (new 2026-09-24/25) - UGS Friends

FriendsUgs.cs behind the Friends.cs facade; started by FriendsRunner.cs once the home screen is shown
and a UGS session exists (Accounts.ServicesReady). Runs for every signed-in player on every platform -
it is not gated on having friends. The product spec is docs/FRIENDS.md, the design FRIENDS-DESIGN.md.

### 8.1 Adding a friend

- By the long code: AddFriendByNameAsync("K7M2QX9A#16522") - a Unity call.
- By the short code alone, or by opening a friend link: FriendLinks.ResolveAsync asks the push
  function for the UGS id behind the 8 characters, then AddFriendAsync(id) (section 9.3).
- From "recently played" or the results screen: AddFriendAsync(ugsId).
- **Mutual accept**: a request is only a request until the other side accepts (the service's own rule).
- **Share**: the Android share sheet with the text "Play Meowtropolis with me! Add my friend code:
  <code>" (GameUi.FriendsWide.ShareFriendCode at 71c63f66). An uncommitted change in flight on
  2026-09-25 makes it "... Tap to be my friend: <link> (or add my code: <code>)". Neither carries the name.
- Client-side limits only (FRIENDS-DESIGN.md calls it an honest deviation): 20 requests an hour, one
  invite per friend per 30 s, one quick message a second. Every unanswered request this phone sent is
  withdrawn after 7 days (ExpireOldRequests), when the game next starts.

### 8.2 Presence - what a friend sees (FriendsRunner.Publish, FriendsUgs.Activity)

SetPresenceAsync on state changes only (home, queue/match, results, pause, resume, quit):
availability ONLINE / AWAY / OFFLINE plus an activity JSON
`{ s: home|match|results, m: solo|online|duel|catball|hunt, n: display name, c: cat id, lv: level,
tz: UTC offset in minutes, v: wire version }`. Unity supplies last-seen. Presence is only delivered to
friends (FriendsUgs.OnRelationshipAdded's comment). `tz` is sent but nothing in the client or the push
server reads it back (the push uses the IANA zone from registration, section 9).

### 8.3 Messages - no free text, by construction

Every message is an Envelope `{ k, i, id, m, l, t }` (FriendsUgs.Envelope):
- `q`: a quick message, `i` indexes Friends.Quick - fixed phrases (eight at first, twelve since HI!, HOW ARE YOU?, OK! and NOT NOW joined; Friends.cs, re-read 2026-11-13): LET'S PLAY!, GOOD GAME!,
  ONE MORE?, WAIT FOR ME, NICE!, SORRY!, THANKS!, BRB. The words never travel; a receiver drops an index
  it does not have.
- `inv`, `ans`, `go`, `cxl`, `lv`, `pm`, `list`: invite, answer, "go" (carrying a 1v1 lobby join code in
  `l`), cancel, leave, party line-up (UGS ids), the leader's list id.

There is no text field. OnMessage drops anything from a sender who is not on the friends list. Block
(FriendsUgs.Block) removes the friendship first, then AddBlockAsync, and drops queued invites from that id.

### 8.4 Recently played - on the phone only

FriendsUgs.NoteRecent, called from GameUi.FriendsParty.NoteRecentPlayers at the results screen: the
last **25** people (and bots, with invented ids "b:..." that never reach Unity) as
`{ id: UGS id, name, cat, mode, at }`. Stored in **friends.json in the app's own storage** with the
friend code, the requests this phone sent (id, name, cat, time), the online-toast stamps and the
request timestamps (FriendsUgs.Store, StoreFile). **Nothing in it is uploaded.** Deleted on uninstall.

The same is true the other way: **other players' phones keep this player's UGS id, name and cat** in
their own recently-played list after a live match.

Also on the phone (PlayerPrefs / SharedPreferences): `meow_friend_name_<ugsId>` - the last real name
seen for each friend, so an offline friend's row is not a code (FriendsUgs.Apply, commit 243ea787);
`push.friendids`, `push.alerts`, `push.asked`; and `meow_push_names` (section 9.2).

## 9. Friend-online pushes and friend codes (new 2026-09-25) - server-push/

### 9.1 What the phone sends (FriendsPush.cs, MeowPush.java) - Android only

**Changed 2026-09-25 (Meowtropolis 7e205601, deployed 06:47): see 10.5.** Once per session, after the
home screen and a UGS session, Android only. The token is registered **only while ALERTS is on and
Friends lists at least one friend** (FriendsPush.ShouldRegister); "I'm online" is sent every session
regardless, because it is the friends' alert, not this phone's:

1. Firebase is initialised by hand from options in code (FriendsPush: app id, API key, project id
   memora-bf520, sender id) and FirebaseMessaging.getToken() mints the **FCM token**.
2. POST /push/register `{ fcm, tz, alerts, platform }` - the token, the phone's **IANA time zone**
   (TimeZone.getDefault().getID(), e.g. "Asia/Jerusalem"), the ALERTS toggle, "android".
3. POST /push/online `{}` - "I'm online", which fans out to friends.
4. POST /push/heartbeat `{}` every 5 minutes while focused, and on resume (or /push/online again after
   more than 10 minutes away).

Every call carries `Authorization: Bearer <UGS access token>`. The server verifies it against Unity's
JWKS (issuer, project cb47c491-..., expiry; ugs.js) and takes the caller's id from `sub` only - no body
field names a player. **No name and no text is sent.** FriendsPush's own summary: "The server gets a
token, a time zone and a boolean."

**Superseded by 7e205601:** switching ALERTS off now calls /push/forget, which deletes the whole
record, and the server also deletes the record when any client registers with `alerts: false`. What
follows was true of the code audited at 71c63f66: switching ALERTS off re-registered with
`alerts: false`; **the token stayed stored** - the client never
called /push/unregister (grep of Runtime/ and Plugins/Android/ for "unregister": no match, while
"/push/register" matches FriendsPush.cs:389 as the control). Turning ALERTS off stops
this phone *receiving* alerts; it does not stop /push/online from alerting this player's friends.

iOS: FriendsPush is compiled out (`#if UNITY_ANDROID`). There is no APNs key.

### 9.2 What the server does and stores (handler.js, store.js, fcm.js)

Named Firestore database **"meowtropolis"** (store.js; not `(default)`, so Memora's committed JSON
backup never sweeps it). Location **eur3** (Europe multi-region) per FRIENDS-PUSH.md's creation record -
the code does not state it; the function itself runs in europe-west1 (index.js).

- `push_players/{ugsId}`: `tokens` (at most **3**, newest wins, each `{t, at, platform}`), `tz`,
  `alerts`, `lastSeen`, `lastOnlineCall`. **From 7e205601:** `tokens`, `tz`, `lastSeen` only, and the
  record exists only while ALERTS is on and there is a friend. /push/heartbeat and /push/online update
  an existing record and never create one (store.js touchPlayer), verified live on the deployed
  function: a heartbeat and an "online" from a player with no record left none (Firestore read 404).
- `push_rate/{ugsId}`: `at`, the 10-minute announce limit (new in 7e205601; it used to be
  `lastOnlineCall` on the player record, which is why "online" created records).
- `push_pairs/{to}_{from}`: `lastSent`. **This is a record of which pairs of UGS ids have alerted each
  other**, so it does reveal that two ids are friends, even though the friend list itself is never
  stored (handler.js: friendsOf is fetched from UGS per call and not kept).

The fan-out on /push/online: for each id UGS lists as the caller's FRIEND (asked of Unity with the
caller's own token, ugs.js createFriendsOf), skip it unless it has a doc, alerts on, a token, was not
seen in the last 10 minutes, is not in 22:00-08:00 in its own IANA zone (an unknown zone counts as
quiet), and the pair has not been alerted in 3 h (a transaction). Then FCM sends a **data-only** message
`{ kind: "friend_online", sender: <caller's UGS id> }`, high priority, 30-minute TTL (fcm.js).
/push/online is rate-limited to once per caller per 10 minutes, server-side.

**The friend's name is cached on the phone only - verified.** fcm.js's payload has two keys, kind and
sender, and handler.js passes only `{ kind, from: me.id }`. MeowPushService.onMessageReceived builds
"<name> is online / Tap to play together" from MeowPush.nameFor(), a SharedPreferences file
`meow_push_names` (id -> name, names cut to 32 characters, cleared when it reaches 200 entries) written
by FriendsPush.RememberName from the friends list, which skips codes and "A FRIEND" (IsStandIn, commit
243ea787). An unknown id reads "A friend is online". Precisely: the name reaches the phone through
**Unity presence** (8.2), not through the push server.

**Retention from 7e205601 (deployed and checked live 2026-09-25 06:47-06:52 local):**
- The push record is deleted by /push/forget (ALERTS off), by a register with `alerts: false`, and by
  the daily scheduled function `pushExpiry` once `lastSeen` is older than **60 days**.
- `push_pairs` and `push_rate` rows are deleted by the same function once older than **1 day**.
- Live check: a planted `push_rate` row with `at: 1` was deleted by one run, which logged
  `push expiry: {"players":0,"pairs":0,"rates":1}`, and the row read 404 after.
- The friend codes and lookup counters (9.3) are not covered: they are still kept until deleted by
  hand.

**Retention as audited at 71c63f66 (superseded):** no TTL, no expiry, no deletion code. FCM tokens that FCM reports as
unregistered or invalid are removed (removeTokens); the fourth phone pushes out the oldest token.
Everything else - the player doc, the pair docs, the friend codes (9.3) and the lookup counters - is
kept until deleted by hand.

### 9.3 Friend codes and friend links - **in the tree, not deployed**

Commits 41a30ed6, 01ab03fd, 5b56f9c3 and 71c63f66 landed on main between 06:00 and 06:13 on 2026-09-25.
Their own messages say "(not deployed)"; a read-only probe at 06:2x returned **404** for
https://meowtropolis-friends.web.app/f/K7M2QX9A while the scores function's /health returned 200 as the
control. So: code present, server routes and page not live.

- **POST /friend/claim `{ code }`** (handler.js claimCode, store.js claimCode): binds the 8-character code
  to the caller's UGS id in `friend_codes/{code}` = `{ owner, at }`, in a transaction, first owner wins,
  never moved. FriendsUgs.EnsureCodeAsync calls it on start until it succeeds (a taken code, 409, draws a
  new one).
- **POST /friend/resolve `{ code }`**: returns `{ id: <owner's UGS id> }`. Needs a valid UGS token;
  counted per caller in `friend_lookups/{ugsId}` = `{ from, n }`, at most 60 an hour, so codes cannot be
  walked. The resolved id goes straight into AddFriendAsync. **This is the one route in either server
  that returns another player's id** (section 2.5's rule is about the scores server and still holds
  there): a UGS id, never the save-file id, and only to a caller who already holds that player's code.
- **The link** `https://meowtropolis-friends.web.app/f/<CODE>` (FriendLinks.LinkFor) - the code and
  nothing else, **no name** (the page's own comment: "a kids' game should not put a nickname into a URL
  that messengers and browsers log"). The page (Firebase Hosting, site meowtropolis-friends,
  server-friend-link/) has no third-party scripts, no cookies, no analytics, sends `Referrer-Policy:
  no-referrer`, and on Android hands to `meowtropolis://friend/<CODE>` with a Play Store fallback.
  FriendLinkManifest.androidlib adds the intent filter; FriendLinks.TakeLaunchCode reads the code and
  FriendsUgs.OpenLink sends the request.
- As with any web page, Google's hosting sees the visitor's request, the code in the path included.
  That is infrastructure logging outside this codebase.

### 9.4 Player cards - **deployed 2026-09-25 ~16:35** (Meowtropolis cb880c6c + the client commit after it)

Why: UGS Friends shares no presence before a friendship and the UGS player name is the friend code, so a
request from a link showed only "FRIEND REQUEST · CODE 3GGUKZ2E" and a blank portrait.

- **POST /friend/card `{ n, c, lv }`** (handler.js putCard): the caller's own cat name (shape-checked: ASCII
  letters and digits, 3-20, a letter), cat id and level, stored as `friend_cards/{ugsId}` =
  `{ n, c, lv, at }` under the token's verified id. The phone sends it once per app start and on a change
  (FriendsUgs.PublishCard, from FriendsRunner.Publish). **New personal data on the server: the cat name
  keyed by UGS id.** The name was already public on the boards (keyed by save-file id) and in presence.
- **POST /friend/cards `{ ids }`** (readCards): returns cards only for ids that UGS, asked with the caller's
  own token (ugs.js createRelationsOf), lists as the caller's FRIEND or as the SOURCE of a friend request to
  the caller. Not an outgoing request's target, not a block, not self; a refused id is indistinguishable
  from an id with no card. At most 50 ids. Verified live 2026-09-25 16:31-16:37 with three throwaway players
  (stranger refused, request sender refused, request receiver served, friend served).
- **Retention:** deleted by the daily pushExpiry once `at` is older than **30 days** (the phone refreshes
  it on every start), and by /account/erase and the accountSweep (account-store.js erasePush, field
  `card`; live: `card: 1`, then `card: 0` on a second erase).
- **On the phone:** friends.json gains `cards` - id -> name, cat, level, fetch time, at most 200, for friends
  and incoming requesters only. Nothing uploaded from it.

**Data Safety effect:** none to the categories. Name, User IDs and App activity were already declared
(section 12); the card is the same name, cat and level already delivered to friends by presence (8.2), now
also shown to someone the player sent a request to, and held on Ben's server with a 30-day expiry.

## 10. Bugs found while reading (not privacy, but Ben should know)

1. **FIXED 2026-09-25 (b310a915, deployed 07:00; see item 4 for the measurements).**
   **notification_open events are silently thrown away, and they take the whole batch with them.**
   Analytics.NotificationOpen is live (called from GameUi.cs:4984), but the server EVENT_NAMES set
   in handler.js does not contain notification_open. An unknown name makes validateEvents refuse the
   batch with 400, and the client treats a 400 as "malformed, discard" - so every event batched
   alongside a notification tap is lost too. One word added to the server set fixes it, plus a
   redeploy.
2. **Pairing two phones breaks every upload from that phone.** OnPairSavePressed sets PlayerId to
   the 8-character pairing code, but the server requires 32 hex characters on /runs, /duel, /events
   and /name. A paired player is refused with 400 everywhere and silently disappears from the
   boards, and their analytics stops arriving - while the panel says "paired - your records are
   shared now".
3. **Billing.SandboxAllowedOnDevice is still true**, as its own comment says it must not be at
   release, alongside ProfileStore.TesterCoinGrant. Not a privacy matter; it is a release blocker
   sitting next to one. (Re-checked 2026-09-25: both still there, Billing.cs:36 and ProfileStore.cs:43.)
4. **FIXED 2026-09-25 (Meowtropolis b310a915, deployed 06:57-07:00 by agent 2 with Ben's go).**
   Confirmed first against the LIVE function, not only the tree, with batches that could not be
   stored: {app_open, t:-5} -> 400 "bad t" (the control: the validator runs and says why);
   {match_health}, {item}, {notification_open} -> 400 "event 0 has an unknown name" each. After the
   deploy: a valid match_end + match_health batch -> 200 {stored: 2}; {keylog} -> 200 {stored: 0,
   skipped: 1}; the control unchanged. The server now stores the three events with their field
   whitelists and SKIPS any unknown name instead of refusing the batch. Batches phones already
   discarded are gone; the loss stopped at the deploy. The windows, from the client commits that
   added each event: notification_open from 2026-09-02 (6c731442), item from 2026-09-05 (d1d0f907),
   match_health from 2026-09-20 (e81e6197); any batch holding one of them in those windows was lost. The original finding, as written:
   **match_health and item events are refused too, the same way as bug 1** (found 2026-09-25).
   Server/handler.js EVENT_NAMES is still the seven names of 2026-09-02 (control: 'app_open' matches);
   the last commit to Server/handler.js is 2026-09-02, and no commit on any branch adds match_health to
   Server/. match_health calls Flush() at once, so the batch it rides in - usually carrying that
   ONLINE match's match_end - is refused with 400 and discarded by the client (Analytics.cs:364-373).
   **If the deployed function matches the tree**, no ONLINE match has been recorded in analytics since
   2026-09-20, and any batch holding a belt-item event is lost as well. Uncertain only in that the
   deployed function was not probed; adding the names to EVENT_NAMES (and their fields to the
   whitelists) plus a redeploy fixes it. Privacy note: the device fields are sent and refused, so today
   they are transmitted but not stored; once the server accepts them they are stored.
5. **Fixed in Meowtropolis 7e205601, deployed 2026-09-25 06:47:** registration only with ALERTS on
   and a friend, deletion on ALERTS off, and a 60-day expiry (see 9.1 and 9.2). The original finding:
   **The push record outlives its purpose.** Every Android player gets a push_players doc whether or
   not they have friends, the ALERTS toggle keeps the token, and no code ever deletes a doc (section
   9.2). Not a bug; a data-minimisation choice Ben may want: register only once there is a friend, and
   call /push/unregister when ALERTS goes off.

## 11. Things the policy must NOT say

- No named regulation. Nothing in the code implements an age gate, a consent flow, a data-export
  route or a documented retention schedule, so claiming any framework by name would be a claim the
  code does not support.
- No retention period in days. There is none in the code.
- Not "we never see your name" - the display name is uploaded and shown to other players.
- Not "no data is ever shared" - Unity and Google are both genuinely in the picture, and the Play
  Games link is new as of today.
- Not "anonymous". The id is random and not derived from the device, which is better than most, but
  a random id that follows a player across matches is still an identifier.

Added 2026-09-25:

- Not "no chat and no messages" or "players cannot contact each other outside a match". Friends
  can send each other eight fixed phrases and invites at any time. The true claim is **no free-text
  chat**, and **only accepted friends** can reach a player.
- Not "your name is not sent in a 1v1" - it has been since wire version 6 (section 3).
- Not "there is no push service" - there is one, on Android (section 9).
- Not "nothing identifies your phone" without a qualifier - the FCM token addresses this install on
  this phone. No advertising id and no hardware id is still true.
- Not "the game never receives your location" without a qualifier - it reads the time-zone setting
  and sends it. No location permission and no coordinates is still true.
- Not "the name never leaves the phone" for alerts - it never passes through *our* server, but it
  reaches a friend's phone through Unity presence.
- **No Firebase project id and no hosting domain in the policy.** Ben plans to move the game off the
  shared memora-bf520 project to its own; the policy already names neither, so keep it that way.
- Nothing that promises a Unity-side deletion Ben cannot perform. **Settled 2026-09-25 (section 13):** he
  can. The Unity account is deleted by the game itself (DeleteAccountAsync) or by the admin API / the
  dashboard's Player Management; Cloud Save and Friends relationships must be deleted separately, and are
  (Unity: "deleting a Player Account doesn't automatically delete player data in Cloud Save, active
  Leaderboards, Friends, etc."). The policy now promises that, and only once the flow is deployed.
- Not "deleted immediately". Deletion is scheduled 7 days out (with DELETE NOW in the game), and a web
  request that cannot reach Unity through a service-account key leaves the Unity half to Ben by hand.
- Not the 7-day request expiry as if it were a retention period. It is a client action run when the
  sender's game starts, not a server deletion.

## 12. Google Play Data Safety answers

Ready to copy into Play Console -> App content -> Data safety. Derived from sections 1-11, for the
build at 71c63f66 **with the friend link deployed**. Unity and Google act as service providers
processing data for the game, which Play does not count as "sharing"; that assumption is behind every
"Shared: No" below. **Uncertain** items are marked; decide them before submitting.

**Overview questions**

- Does your app collect or share any of the required user data types? **Yes.**
- Is all of the user data collected by your app encrypted in transit? **Yes** - HTTPS to both
  functions, to Unity and to Google. *Uncertain:* the Relay fallback when DTLS is not offered
  (section 3). Answer Yes only if Relay's plain endpoint is still encrypted, or once the fallback is
  removed.
- Which account creation methods does your app support? **None the player performs.** Unity's
  anonymous account and the Play Games link are created automatically. *Uncertain* whether Play treats
  that as account creation (which would require a web deletion link); if it does, the deletion email
  below is the path.
- Do you provide a way for users to request that their data be deleted? **Yes.** **From section 13, once
  deployed:** in the app (Settings -> DELETE ACCOUNT; the YOUR ACCOUNT step was portrait-era, corrected 2026-11-13) and on the web at
  https://bendabas.github.io/meowtropolis-legal/delete.html (form, or email). Before that deploy, the
  honest answer is email only.
- **Account deletion (the Data deletion section of the form).** Play treats the Unity account plus the Play
  Games link as an account the app creates, so it asks for the delete-account URL: use
  https://bendabas.github.io/meowtropolis-legal/delete.html. "Do you provide a way for users to request
  that some or all of their data is deleted without requiring them to delete their account?" **Yes**:
  friends can be removed and blocked in the game, ALERTS off deletes the push record, and the email route
  takes partial requests. *Stated there too:* the 7-day grace, and what is kept (section 13).

**Data types collected** (Collected: Yes; Shared: No; Processed ephemerally: No, unless stated)

| Play category -> type | What it is here | Required or optional | Purposes |
|---|---|---|---|
| Personal info -> Name | The cat name (a nickname; generated by default, may be typed). Uploaded with runs, duels and names; in Unity presence and lobbies; in the player card (9.4) | Required (a name is always assigned and uploaded) | App functionality |
| Personal info -> User IDs | The random save-file id; the UGS player id; the friend code | Required | App functionality, Analytics, Account management |
| Device or other IDs | The FCM token (Android only) | **Optional** (from 7e205601: registered only while ALERTS is on and the player has a friend; deleted when ALERTS goes off, or after 60 days unused) | App functionality |
| Location -> Approximate location | *Judgement call.* The IANA time-zone name (push; optional, stored only with the FCM token under the same rule) and the UTC offset (lobby, presence; required). Never coordinates, no location permission | Required (the UTC offset); the push time zone is optional | App functionality |
| Financial info -> Purchase history | The purchase analytics event: coin pack id, coins granted, new balance; coin spends | Required | Analytics |
| Messages -> Other in-app messages | The eight fixed quick phrases and invites, relayed by Unity Friends between friends | Optional (only if the player uses Friends) | App functionality. *Uncertain* whether Unity stores them or relays them ephemerally |
| App activity -> App interactions | Analytics events (app open, match start/end/quit, claims, tutorial, reminder taps, items) and match results for boards and ghost runs | Required | Analytics, App functionality |
| App activity -> Other actions | Friends list, requests, blocks and presence (online, mode, level, last seen), held by Unity | Required (presence is published for every signed-in player; only friends can read it) | App functionality |
| App info and performance -> Diagnostics | match_health: device model, OS version string (with the firmware build number), GPU name, RAM, cores, frame rate, network quality (ONLINE-mode matches of 5 s or more) | Required | Analytics. Stored since the 2026-09-25 deploy (b310a915) |

The Play Console asks the same four questions for each type above, and the answers are the same for all:
collected Yes; shared No; ephemeral No (except as noted); deletable on request Yes for everything on
Ben's servers. For Unity-held data (friends, presence, player name): **from section 13, once deployed**,
DELETE ACCOUNT removes the relationships, the Cloud Save slot and the Unity account itself; before that,
only removing friends and blocking in the game.

**Not collected** - answer No: email address, phone number, physical address, race or ethnicity,
political or religious beliefs, sexual orientation, other personal info; precise location; payment info
(Google Play Billing handles it; the game never sees it), credit score, other financial info; health,
fitness; emails, SMS or MMS; photos, videos, voice or sound recordings, music, other audio; files and
docs; calendar; contacts; in-app search history, installed apps, other user-generated content, web
browsing history; crash logs.

**Not in this list, deliberately:** the daily reminders (scheduled on the phone, nothing sent), the
purchase receipts (on the phone only), and "recently played" (on the phone only).

**Also for Ben before release:** FRIENDS-PUSH.md flags that Play's policy on notifications in apps for
children needs checking. That is a Families-policy question, not a Data Safety one.

## 13. Account deletion (built 2026-09-25, NOT deployed)

Meowtropolis docs/ACCOUNT-DELETION.md is the design; the code is server-push/account*.js, ugs-account.js
and Runtime/Meta/AccountDeletion.cs. Read from the code as committed on 2026-09-25, before any deploy.

**Where every piece of a player's data lives, and what deletes it:**

| Where | Keyed by | Deleted by |
|---|---|---|
| (default) meowtropolis_runs, _best_<arena>, _duel, _names, _events | save-file playerId | /account/erase or the daily accountSweep (account-store.js eraseScores); boards found by listing collections |
| meowtropolis DB push_players, push_rate, friend_lookups, friend_codes, friend_cards, push_pairs | UGS id | the same (erasePush); pairs matched on the document id; friend_cards also swept at 30 days unrefreshed |
| UGS Friends relationships (friends, requests, blocks) | UGS id | /account/erase with the player's own token only (Friends has no service-account route) |
| UGS Cloud Save (agent 4's profile copy, when it ships) | UGS id | /account/erase with the player's token; the sweep with an admin key; the client's own hook as a fallback |
| UGS Authentication account (and its Play Games link) | UGS id | the game (DeleteAccountAsync) last; the sweep with an admin key; else Ben in the dashboard |
| The phone: profile, friends.json, outboxes, receipts, PlayerPrefs, SharedPreferences | - | Android clearApplicationUserData() after the server steps |

**New data this flow itself stores** (named database meowtropolis): account_deletions/{ugsId} =
{ugs, player, requestedAt, dueAt, source, ref?, contact?} for 7 days; an unmatched web request
{code, name, contact?, requestedAt, ref} for up to 30 days; account_web_rate/{day} = {n}; and
account_manual/{ugsId} = {at, needs} when the Unity half is left for a human. The optional contact email
is new personal data, collected only on the web form, and deleted with the request.

**Not deleted, stated in the policy:** Google Play purchase history; the Play Games link on Google's side;
Cloud Logging request logs (default retention 30 days, not checked on this project); other players'
"played with you" lists on their phones; Unity's own gateway IP logs (30 days, Unity's Friends privacy page).

**Uncertain until deployed and tested:** that the push function's service account may delete in the
(default) database (same project, so expected); that Unity's Friends and Cloud Save client REST routes
accept DELETE with a player token as documented; that a deleted Unity account ends the Friends retention
of its id as Unity's privacy page implies for the sweep path, where relationships cannot be removed first.

## 14. Ads, the age question, the server wallet (re-checked 2026-10-14, for the 13 October policy)

The 25 September policy said "no ads" and "the game never asks your age". Both stopped being true:
rewarded videos from Google AdMob (Meowtropolis docs/ADS.md, sections 4-12) and, on 2026-10-13, one
neutral age question (Meowtropolis 849b090bc). Ben ruled the game is for every age, so Google Play's
Families policy and COPPA apply. Read from the Meowtropolis tree at 8864a0de0 (store bundle 0.3.15,
version code 46 is the first one carrying the age question).

**Ads (Android only).**

- Every ad request is child-directed, under the age of consent, rated G, non-personalised, whatever
  age the player gave: `Runtime/Meta/AdsGoogle.cs` lines 59-61 (`TagForChildDirectedTreatment.True`,
  `TagForUnderAgeOfConsent.True`, `MaxAdContentRating.G`). So the age answer never changes the ads.
- The advertising ID cannot be read: `Editor/AdsBuildSetup.cs` removes `com.google.android.gms.permission.AD_ID`
  and the three `ACCESS_ADSERVICES_*` permissions from the launcher manifest after Gradle generation.
  The Google library still uses an app set ID (per-developer, not per-advertiser), which the policy names.
- Only rewarded videos the player chooses to start. No banners, no interstitials. No ads on iPhone
  (the plugin's iOS files are switched off; `Ads.Supported` is false there).
- The video reward proof (server-push/ads-ssv.js): Google calls our server with the player's UGS id
  (set by the phone as AdMob's user id) and a random nonce; the proof is stored in
  `meowtropolis_video_proofs` with `expireAt` 30 days on (`PROOF_KEEP_MS`). **Firestore's TTL policy on
  `expireAt` was enabled 2026-10-14 00:2x** (gcloud firestore fields ttls update, database meowtropolis;
  state CREATING at the time of writing, Google finishes it on its own). Account deletion erases the
  proofs by `userId` (account-store.js `erasePush`). The switch is `off` until real AdMob ids exist,
  so today nothing is written there by real players.
- Unity's own collection is off: `ProjectSettings.asset` `submitAnalytics: 0` (hardware statistics)
  and `UnityConnectSettings.asset` `m_EngineDiagnosticsEnabled: 0` (Meowtropolis 310d24861).
  Note: Unity's build rewrites `UnityConnectSettings.asset` `m_Enabled`; it does not touch the two
  fields above (checked in the 0.3.15 build's diff).

**The age question.**

- Asked once, on a neutral screen (no default age, no hint of the "right" answer):
  `Runtime/UI/AgeGateScreen.cs`. Stored on the phone as a band only - under 13, or 13 and over
  (`Runtime/Meta/PlayerAge.cs`, `ConsentAge = 13`); the number of years is not kept or sent.
- Under 13: strangers never see the typed name. Enforced on the servers, not trusted to the phone:
  - scores service (Server/handler.js 150-184): every write and every read replaces a child's typed
    name with `aliasFor(playerId)` (a generated two-word name, Server/vocabulary.js); the first time an
    id is known to be a child, every row it already has is renamed and its registry names released;
    the mark is sticky (a later "13 or over" does not lift it). Stored in `meowtropolis_children`.
  - push service (server-push/handler.js 124-128, 332-370): a child's player card carries the typed
    name for accepted friends and the generated one for everyone else; a friend request's sender sees
    only the generated one.
- Accepted friends see the typed name (Ben's ruling 2026-10-13). This goes through Unity Friends
  presence and our player cards, never a public board.
- Account deletion erases the child mark and the mice-table row (Meowtropolis f9c497489,
  account-store.js `eraseScores` `mice` and `child`).

**The server wallet** (Meowtropolis docs/WALLET.md, live since 2026-10-04): coins, fish, levels and
everything owned are kept in `meowtropolis_wallet/{ugsId}` with the save-file id, a random id per
phone and recent match times; erased whole by account deletion (`erasePush` `wallet`). Purchase rows
are anonymised, not deleted (the token hash is what stops a purchase being credited twice).

**Analytics context.** Each event batch carries the game version, platform, store install flag,
country as set on the phone (SIM, network or locale, never a position), language, model, memory,
UTC offset and first-open time - so that test phones and real players can be told apart. The policy's
"How the game is used" table lists the new events (wear, screens, level up, real-money pack, review
and update prompts).

**Not verified.** The under-13 path has not been played on a phone (it would mark Ben's shared
test account as a child for good; it needs a phone with no account). A real AdMob callback has never
arrived (test ids only, docs/ADS.md 12.5).

**Data safety consequences.** Section 12's answers predate ads. The Play Console form was refilled on
2026-10-13 with ten data types and the ads declaration set to Yes (saved, not submitted: Play will not
submit it until the target-audience form is finished). Before submitting, check it declares "Device or
other IDs" for the app set ID used by Google's ad library.

## 15. The 13 November 2026 re-check: what the policy had fallen behind on, and the Terms of Use

Audited against Meowtropolis main at b278f7e84: 33 server routes (14 scores, 19 push), 4 scheduled jobs, the 16
analytics events the scores server accepts, the 14 ctx fields, the 2 Firebase events. Control: the searches found the
match upload (`POST /runs`, Server/handler.js), the deletion routes (server-push/account.js) and Firebase's `logEvent`
(MeowPush.java). Each correction below and where it comes from:

- **Deletion left the stats behind.** `eraseScores` deleted `meowtropolis_events` only; the per-install rollup
  `meowtropolis_stats_players/{id}` (and tombstones `mergedInto` it, and same-`acct` siblings),
  `meowtropolis_stats_accts/a_<ugs>`, `meowtropolis_boots/{id}` and `meowtropolis_live/{id}` stayed. Fixed in
  server-push/account-store.js `eraseScores(player, ugs)` (statsPlayers, statsAcct, boot, live), tests in
  test-account.js. The site totals (`meowtropolis_stats/agg_*`, summaries) carry no ids and stay; the boots cache's
  `gotIds` is rebuilt from boot rows each refresh (Server/boots.js 137).
- **"The usage records cannot be read over the internet" was false.** Server/firestore.rules lets the owner's Google
  account read `meowtropolis_stats_players` and `meowtropolis_live`; the stats site reads them (Stats/firebase.js).
  Now: read only by Ben on a private page that opens only for his account.
- **Launch ping** (BootPing.cs, Server/boots.js, 2026-11-10): sent every launch, before the age question; install id,
  country, language, model, GPU, RAM, tz, installer, load timings. Kept in `meowtropolis_boots`. Now in "When the game
  starts loading".
- **Playing-now list** (Server/live.js, firestore-store.js `putLive`): one row per player with player id, acct, cc,
  lang, dev, v, screen/match, level, the public name (a child's generated one) and the child mark; Firestore TTL on
  `expireAt`, LIVE_KEEP_MS 3 days. Now in "Who is playing right now".
- **Under-13 mark on the server** (`meowtropolis_children`, POST /age) and the child card fields `k`/`a`
  (server-push/handler.js 127-130, 338). Now stated under "Your age" and the player card.
- **Refunds** (server-push/refunds.js, wallet.js `clawbackPurchase`, 2026-11-10): daily voided-purchases read, fish
  taken back below zero, starter cat removed, refund note on the wallet. Now under "Buying coins".
- **Gift codes** (server-push/gift-codes.js): typed code sent; `gift_redeemed/{ugs}_{CODE}`, `gift_tries/{ugs}`;
  erased by `erasePush` `gifts`. Now under "Your coins and what you own".
- **Two-group tests** (`ab` ctx field, Server/handler.js CTX_FIELDS; server-push/game-switches.js `switchesFor`): the
  group is a hash of the player id. Now under "How the game is used".
- **match_health is sent for solo matches too** since 2026-10-22 (MatchHealth.cs 149-150): the table row now says any
  match. **ctx carries `gpu` and `gfx`**: now listed.
- **Purchase rows hold `uid` and `playerId`** until deletion (test-account.js purchases test): now stated.
- **Retention**: "no automatic deletion schedule" was wrong (1-, 3-, 30-, 60-day expiries exist); rewritten.
- **The web form's optional email** (server-push/account.js `contact`) is kept with the request and deleted with it.
- **iPhone update check** (UpdateGate.cs 350, itunes.apple.com/lookup by bundle id): Apple named as a third party.
- **New section "Why each thing is used, and your rights"**: legal bases (contract / legitimate interest / consent),
  rights, one-month answer, complaint to a local authority (Philippines: National Privacy Commission), transfers.

Checked TRUE and unchanged: no player id is ever returned by a board or run route; Firebase gets only
`tutorial_complete` and `first_play`, no parameters; Unity analytics, crash and performance reporting off
(`submitAnalytics: 0`); no IP stored by our code; no location, device ID or advertising ID read by our code; the
13-17 and 18+ bands never reach our servers.

**Terms of Use (terms.html, new).** Written after reading Supercell's, Rovio's, SYBO's and Miniclip's terms and two
small developers' (Pixelbuf, Nitrome), for proportion. Deliberately left out as overreach or void against consumers
in the EU and the UK: arbitration, class-action waivers, exclusive courts, total liability exclusion, "no refunds
ever". Cap: the higher of 12 months' in-game payments or US$50, with the carve-outs the law requires. Apple's
standard EULA kept rather than a custom one. No country of residence and no chosen law named (Ben, 2026-11-13: keep
the developer's country out wherever it is not required); a consumer's home protections and courts are stated.

**Not done, and needed before Europe/UK go live (none applies to the Philippines-only release):** the EU online
withdrawal function (Directive 2023/2673, from 19 June 2026) if the game ever sells outside the stores' checkout;
an EU/UK representative (GDPR Art. 27); consent before analytics in the EEA/UK (ePrivacy); a pass against the UK
Children's Code; Play trader status. **Philippines, to watch:** age is "sensitive personal information" (RA 10173
s.3(l)); registration with the NPC applies once sensitive data of 1,000+ people is processed (Circular 2022-04, read
from secondary summaries only), so count the Philippine players with an age answer before that.

---

## 14. The iPhone (2026-11-26, read against Meowtropolis main f2e62e8ad)

What an iPhone build sends that section 1's Android list does not show, each from the code:

- **Apple Push Notification service** for friend alerts: the APNs device token (IosPush.cs, FriendsPush.cs iOS arms)
  goes to the push function's /push/register with platform "ios", time zone; the server sends through Apple
  (server-push/apns.js) with only the sender's Unity id. Permission asked at the first friendship or ALERTS switched
  on, never at launch. The alert text is English.
- **Google AdMob on the iPhone** (AdsGoogle.cs, MEOW_IOS_ADS): reward videos only, as Android; **never personalised for
  any age** (AdsGoogle.IosNeverPersonalised: PublisherPrivacyPersonalizationState Disabled for every audience); no
  App Tracking Transparency prompt, so no IDFA is available to the SDK. Same child / teen tags and ratings.
- **Google Analytics for Firebase on the iPhone** (Assets/Plugins/iOS/MeowFirebase.mm, pod FirebaseAnalytics/Core,
  i.e. without the advertising identifier): automatic first_open / sessions, plus tutorial_complete and first_play
  once each (Analytics.GoogleEventOnce). Info.plist GOOGLE_ANALYTICS_DEFAULT_ALLOW_AD_PERSONALIZATION_SIGNALS false and
  GOOGLE_ANALYTICS_IDFV_COLLECTION_ENABLED false (IosAppleAccountPostProcess).
- **Game Center** sign-in (MeowGameCenter.mm, Accounts): Game Center's identity-verification signature for this game's
  player, passed to Unity Authentication; the game stores no Apple ID, name or email.
- **App Store purchases** (AppleStoreBilling.cs, MeowStoreKit.mm): the transaction id goes to the push function, which
  asks Apple's App Store Server API about it (server-push/apple-verify.js); the purchase carries appAccountToken = a
  UUID form of the scrambled player number (wallet.js appleAccount); App Store refunds are read daily from Apple's
  notification history (apple-refunds.js).
- **Unchanged from Android:** the game's own analytics (platform "ios", build class store / testflight / sideload),
  the boot ping (since 2026-11-26 timed from the kernel's process start, MeowLaunch.mm), region from the iPhone's
  Region setting (MeowRegion.mm), no location, contacts, photos, camera, microphone.

## 16. Europe: usage stats only with a yes, and an anonymous count (2026-12-11, read against Meowtropolis main 2124623c9, ships in 0.4.2)

- `Assets/Meowtropolis/Runtime/Meta/StatsConsent.cs`: a phone whose country (SIM, network, region setting, as the
  stats' `cc`) is in the EEA, the UK, Switzerland or the EU's outermost regions sends no usage records before a yes:
  they wait in the analytics outbox; YES sends them, NO (or an age under 18) deletes them. The launch ping is not sent
  without a yes. Google Analytics for Firebase is off from the first launch (`Assets/Plugins/Android/MeowConsent.java`,
  `Assets/Plugins/iOS/MeowFirebase.mm`) and on only after a yes.
- Only a player who answered 18+ is asked, once, right after the age answer: "SHARE GAME STATS?" with YES / NO THANKS,
  nothing pre-ticked, the privacy policy one tap away. Under 18 in Europe: never asked, nothing sent. Settings has a
  GAME STATS switch (Europe adults only) - seen in Meowtropolis `Build/Preview/ui-stats-settings-on.png`.
- `Assets/Meowtropolis/Runtime/Meta/EuropeCount.cs` + Server `POST /count` (docs/ANALYTICS.md "Europe's anonymous
  count"): every copy in Europe, whatever the answer or age, sends `open` items (first launch of the day 0/1, first
  launch ever 0/1, whole days since the first launch) and `match` items (game, map, seconds, place, field, live 0/1),
  with an envelope of version, platform, store/test and country only. No player id, account, device model or time
  zone; the server keeps no IP, never logs the body, and only increments one Firestore document per UTC day
  (`meowtropolis_counts/{day}`), by country. Grounds: the anonymous audience-measurement exemption (CNIL); not consent.
- The server's `europeStats` block can turn the question (`ask`) or the count (`count`) off, or send full stats with no
  question (`full`); `full` is off and would make this section untrue - if it is ever turned on, the policy must change
  first.
- Policy changes: new section `#europe` ("In Europe: only with a yes, and an anonymous count"), one sentence each in the
  launch note, the Google count (`#first-open`), "Why each thing is used" and the children's section; dateline
  11 December 2026.

## 17. Reminders sent by the server (2026-12-21, read against Meowtropolis branch claude/wizardly-curie-d1e5dd; ships in the version after 0.4.8, switched OFF)

Until now every come-back reminder was an alarm the phone set for itself and the policy said "nothing is sent to us or
to anyone else in order to send them". That sentence stops being true the day the server's switch is turned on, so the
policy changes FIRST. Code: `server-push/reminders.js` (the rules), `remind.js` (routes and the 15-minute job),
`remind-store.js`; phone `Runtime/Meta/ReminderPush.cs`, `Plugins/Android/MeowPush.java`, `MeowPushService.java`.

**When anything is sent at all.** Only on Android, only when the phone allows the game's notifications, and only when
the server's file says it could send that player something (`reminders.on` true and a kind given to the server for
their group, a campaign that is on, or the player on the testers list). Otherwise the phone sends nothing and deletes
a record that exists (`POST /remind/forget`). As shipped (`"reminders": { "on": false }`) no phone sends anything and
the server keeps nothing.

**What the phone sends** (`POST /push/remind/register`, with the Unity sign-in token, `ReminderPush.BuildBody`):

| Field | What | For |
|---|---|---|
| `fcm`, `platform` | the notification address (the same one friend alerts use), and whether it is an Android or an iPhone address | to reach the phone, by the right delivery service |
| `now` | the phone's clock at that moment | compared with the server's and **not kept**: a phone whose clock is more than 10 minutes off is given no NEW server reminders (its "10:00" would arrive at another hour); the ones it had already handed over are still sent, and the phone is taken out of the record only when it has none |
| `ab` | the test-group label the server itself gave this phone with its settings (for example `remind1:b`) | to send by the same group the phone set its alarms by |
| `ack` | which of the planned reminders the phone already treats as the server's (slot and time) | so that switching the server off loses nobody's reminder |
| `tz` | the phone's time-zone setting | the right hour, never at night |
| `lang` | the game's language (one of ten) | the text's language |
| `app` | the game's version | campaigns by version |
| `age` | **only** `u13` or `13+` (never the age or the year) | campaigns may leave children out |
| `plan` | up to 16 rows of {slot, time, kind, game?}: which reminder the phone planned and when. **No text**: the two lines stay on the phone | when to send |
| `pid`, `cc`, `lv`, `m`, `cat` | the save's player id, the region setting, the player's level, matches played, the current cat's name (the character's, "Whiskers": never the player's cat name) | campaign targeting, the `{cat}` placeholder. **Left out entirely for a phone in Europe unless an ADULT said yes to sharing game stats** (`ReminderPush.FullAllowed`: in Europe a player under 18 never sends them, whatever the server's `europeStats` says; an adult only after the yes). Corrected 2026-12-21 after review: the first build used `StatsConsent.Allowed`, which is true for a minor when `europeStats.full` is on, and the policy already said "under 18 there, they are never sent" |

Not sent: the player's name, the device model, the advertising id (the game never reads it), location, coins, what is
owned, friends.

**What the server keeps** (named database meowtropolis): `remind_players/{ugsId}` = the fields above (but `now`), up to 3
addresses each with its platform and the time it was last used, a short hash of each address (`tokenIds`, to find an
address that signs in as another player: it is then taken out of the first player's record, so one phone never gets two
players' reminders), each phone's own plan, `lastSeen` = when the game was last open (**why:** a campaign is aimed at
"away N to M days", and the record is deleted 60 days after it), the time a send last failed per kind (a day at most),
the last reminders sent (at most 30, none older than 14 days: time, kind, which text, a random
message id), which text each kind used last, per-campaign counts, and how many went unanswered.
`remind_sent/{random message id}` = {time, day, kind, platform, arrived}: no player in it.
`meowtropolis_stats/reminders` in the (default) database = sums by day and kind (sent, failed, arrived, shown), no
player. Nothing is written to a log but the sign-in id and the kind of a message sent.

**No words are taken from a phone.** A plan row that carries text is refused (`plan text is not accepted`): an Android
phone shows the text it kept itself, and there is no iPhone side yet.

**When the server's switch is turned off** (or its file is refused): no new record is made and nothing new is taken, but
a reminder a phone had already handed over (the phone's own alarm for it is off) is still sent at its time, by the
build's own limits and hours and in the phone's own words; the record goes when the phone next opens the game, or when
that reminder has been sent after a leaving upload, or after 60 days.

**One phone leaves, not the account** (second review): `/remind/forget` carries the phone's own address, and it,
"notifications off" and a dead address each take that one phone and its plan out of the record; the record goes when
no phone is left. A phone whose clock is wrong gives nothing new, but a reminder it had already handed over is still
sent (as when the switch is off).

**How the phone sends it** (no data change): the upload is an Android job (`MeowRemindWorker`, androidx.work, already in
the build with Google's ads library), so it can leave after the game is closed. The request (address, sign-in token,
body) waits in the game's own private storage on the phone until it has been answered, then is removed.

**When it is deleted:** notifications switched off on the phone (the next launch sends `/remind/forget`); the file no
longer wanting a record for that player; every address reported dead by Google; 60 days without a launch (daily
sweep); DELETE ACCOUNT (`account-store.js erasePush` now deletes `remind_players`; test-account.js). `remind_sent`
rows go after 7 days, the day sums after 120 days.

**What goes through Google (FCM) and, when the iPhone side is built, Apple:** a data message holding the reminder's
slot and time, a random message id and the screen to open; for a text from the server's file, that text. A text may
hold the cat's name. No player name, no id.

**What the phone tells the server when a reminder lands** (`POST /push/remind/recv`, no token): the random message id
and shown yes/no. It names no player and is counted once.

**New in the usage records** (`/events`, so only under the same rules as every usage record, Europe's yes included):
`notif_recv` {which reminder, phone or server, shown / held / due} sent at the next launch (for the phone's own alarm
the value is `due`: its time passed. The game cannot know whether the phone showed it, and the policy's table says so), and `notification_open`
now also says phone or server.

**Hours and limits (for the policy's promise):** never from 21:00 to 08:00 on the player's own clock (fixed in code,
`QUIET_FROM` / `QUIET_UNTIL`; the file can only narrow it); at most `caps.perDay` a day (1-3, default 1), the phone's
own counted too. An admin's "send now" to one named player is refused in those hours; forcing it by hand is possible
**only for the ids on the file's testers list** (our own phones), never for a player, and its hand-typed text is
checked for rank words like the file's. **A send by hand is also held to three a day for anyone who is not a tester**
(second review, 2026-12-21: the first build let it pass the limits for any player, which made the policy's "never more
than three" untrue), counted with the phone's own and the server's reminders of that day.

**Children.** A child's record holds what the table says (in Europe never the `pid` row), the texts are about the
game only, nothing is used for ads, and nothing goes to anyone but Google's delivery service. A campaign can be
limited to 13+ (`who.age`). The record exists only if a parent or the child allowed notifications on the phone.

**Admin routes** (`/push/remind/admin/send`, `/admin/player`): off (`REMIND_ADMIN = false`), behind a random secret
when on; `player` returns one record with each address shown only as its last 6 characters. Ben only.

**Data Safety (Play Console):** no new data TYPE: the device id (FCM token), app interactions and the pseudonymous
player id are already declared, collected, not shared, for app functionality. Reminders are "app functionality", not
advertising or marketing of third parties. *Uncertain:* whether Play counts come-back reminders under "Developer
communications"; if that purpose is offered for these types, tick it too.

**Policy changes:** new section `#reminders` ("Reminders") after Friend alerts; the "kept only on your phone"
reminder line rewritten; two rows in the usage-records table; the retention list; one line in "Why each thing is used"
and in the children's section; the reminder record named in the deletion lists (index.html and delete.html); dateline 21 December 2026.

**Must NOT be said:** that reminders are always sent by the server (they are the phone's own unless switched), that
iPhone gets them (not built), or that a reminder is never sent at night by the PHONE's own alarm at exactly the hours
above (the phone's own evening reminder is 20:00 and the server can set it 17-21 via `notify.evening`; 21 is outside
the server's sending hours, so only the phone could ring at 21:00).
