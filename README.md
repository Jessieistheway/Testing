# Testing

Birthday Cash Challenge with separate Game Master and player consoles. The Game Master controls rounds, music cues, timers, sound effects, and scoring; the pink player screen shows the wager and hint-free instructions.

The Game Master console has a login-code screen. Because this is a public static site, that screen is only a casual interface gate, not secure authentication.

## Running a game

1. Open the site on the Game Master's device, enter the GM code, and choose **Open Player Screen** or **Copy Player Link**.
2. The player reads the game overview, then the current stage's instructions and example, chooses a wager, and starts the stage.
3. For stages 1–3, the GM plays or presents three questions and records each answer. Two correct answers wins the stage. For stage 4, stopping between 98 and 102 seconds wins.
4. The wager is settled once per stage. The player advances to the next stage from the result screen.

## Connecting separate devices

Same-browser tabs synchronize locally. To connect separate devices:

1. Create a Supabase project at https://supabase.com/dashboard. Realtime is used for transient game-state broadcasts; this app does not require a database table.
2. In the app, choose **Connect Devices** and enter the project's HTTPS URL and **publishable** (or legacy `anon`) key. Repeat on the other device using the same project.
3. On the GM device, use **Copy Player Link** and open that link on the player device. The link carries the room ID that pairs the consoles.

The project URL and publishable key are stored in that browser's local storage. Never enter a Supabase service-role/secret key. The Realtime room is public to anyone with its link, and the GM code is visible to visitors of this public static site; neither is secure authentication.

## Project page

https://jessieistheway.github.io/Testing/
