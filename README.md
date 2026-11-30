# Routes

A calm city-traffic puzzle for your phone, inspired by Mini Motorways. Draw roads from houses to the building of the same colour and keep the city moving.

**Play:** https://routes-game.onrender.com/

- Five cities to unlock, a daily map that is the same for everyone, and an endless mode that keeps growing.
- Motorways, bridges that bend and cross, roundabouts, traffic lights, diagonal driveways.
- Challenge links: after a daily map, tap **Challenge friends**. They play the exact same map with your score to beat.
- Builder mode: endless, with Mini Motorways-style materials (a weekly upgrade choice and the shop). New homes, shops and colours only arrive while your town runs smoothly: homes connected, every shop reachable, no shop maxed out and traffic flowing. While it's paused no new orders pile up, so a shop can catch up. Shops are harder to max out than in the other cities: new orders go to a nearby shop of that colour that has room, a home whose car is still out on a trip usually waits before ordering again, and the overflow ring fills slower and drains faster. A tag at the top says what's holding it back; tap Show on it to fly to the problem (tap again for the next one). Shops no home can reach get a dashed ring like disconnected homes, and labels turn see-through over anything that needs a road. The map grows into separate named towns with open country between them; each town has small store groups on paved plazas, and homes form named neighbourhoods, outlined on the map, with wide gaps between. Each town's second neighbourhood is a large one (up to 12 homes, with a slightly bolder name) that keeps at least 6 open tiles around it; towns with one get a bit more room and a few more homes. Buildings remember which town they were built in. The Builder world has no practical size limit: it grows only when the towns need room, and new towns keep coming (tested to 16+ towns). While there's no room for a new town yet, the newest town picks up shop colours it's missing so it keeps growing. New buildings never take the last open side of a driveway. Zoomed far out, only town names show. Pinch zoom goes much closer than before. Let go of a pinch mid-swipe and the map glides to a stop. A corners button (shown when zoomed in) takes you back to the whole map, replacing tap-empty-ground-to-zoom-out. In Builder mode, tap a town's name to fly to it. On a computer: scroll wheel zooms at the cursor, trackpad pinch (or Ctrl/Cmd + scroll) zooms, two-finger trackpad scroll or Shift + wheel pans, right- or middle-drag pans (with a glide), WASD / arrow keys pan, + and - zoom, 0 or F shows the whole map. Clicking no longer zooms in by itself (that's for touch). Once there are two towns, each gets a visitor centre (dark, with a gold star) on the edge facing its neighbour. Linking towns is optional: run a road from one town's homes to another town's visitor centre and those homes send visitors, each worth 2 trips, plus 6 free road tiles for every 8 visitors. An unlinked visitor centre does nothing and never holds up growth. Builder scores stay off the leaderboard.
- Shops level up as they serve customers (after 15, 40 and 80 deliveries), growing a little each time and holding 3 more waiting customers per level. Dots under a shop show its level.
- Easier to read: a first-game hint shows how to draw a road, and houses that can't reach a shop of their colour get a pulsing ring.
- OG mode (a switch on the city picker): shops keep their driveways and buildings can't be moved, for the classic challenge. Works with any city. Only OG games go on the leaderboard.
- Hold a house or shop, then drag it to move it; it lays its own short road to the nearest road. Tap or drag out of a shop to turn it, like a house.
- Make an account (username + password) to keep your progress on every phone.
- Pick your name when you first open it, then compete on global leaderboards (all-time and today's daily map). Levels, undo, pause-and-build.
- A shop: trade road tiles for roundabouts, traffic lights, motorways and bridges.

Everything is one file, `index.html`. No build step.

## Leaderboard setup (Supabase)

The leaderboard runs on a free Supabase project. The game talks to it straight from the browser, so there's no server to run. Players only pick a nickname. Each device keeps a random secret, so nobody can change anyone else's score.

It's already set up on the `routes` project (`vyyckdylaujxcbwxxijg`). To move it to a different project:

1. **SQL Editor → New query:** paste in [`supabase.sql`](supabase.sql) and press **Run**.
2. **Project Settings → API:** copy the **Project URL** and the **publishable key**. Both are meant to be public.
3. In `index.html`, set `SB_URL` and `SB_KEY` to those two values and push.

Without the keys, the game works normally and the leaderboard says it isn't switched on yet.

Accounts are username + password, checked inside the database (passwords are bcrypt-hashed, five wrong tries locks the account for a minute and longer after that). There's no email, so there's no password reset. Logging in on a phone that already has guest scores folds them into the account. Saves sync to the account, and stats are merged so an older phone can never lower them.

The SQL keeps the tables locked. The browser can only call three functions: post your score, post your daily score, and read the board. Scores only ever go up. Names are limited to 2–16 letters, numbers, spaces and `- _ .`. Daily scores are only accepted for today's map. These checks were tested against a real Postgres database.

## Hosting

Hosted on Render as a static site (`routes-game`), deployed from `main`. Every push goes live automatically.

## Saves and syncing

Every map keeps its own game in progress: each city, Builder mode and the daily map. The start screen continues the one you played last and lists the others under "Your other maps"; picking a city that has a game going resumes it, and "Start over" (tap twice) replaces it.

Games save on the device every 5 seconds. When you're logged in they also go to the cloud at most every 20 seconds while you play, and straight away when you pause, open the menu, finish a week or leave the app. The cloud is read when the app opens, when you log in, and when you come back to the app. For each map the newest copy wins; a finished game leaves a marker so an older copy on another device can't bring it back. The game you're playing right now is never swapped out from under you.

