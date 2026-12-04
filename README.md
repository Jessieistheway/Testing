# Testing

Birthday Cash Challenge with separate Game Master and player consoles. The Game Master controls rounds, music cues, question timers, sound effects, and scoring; the player controls the Stage 4 stopwatch.

The Game Master console has a login-code screen. Because this is a public static site, that screen is only a casual interface gate, not secure authentication.

## Running a game

1. Open the site on the Game Master's device and choose **GM Console**.
2. Use **Copy Player Link** and open that link on the player's device.
3. The player reads the stage instructions, chooses a wager, and starts the stage. A win returns the stake plus an equal amount in winnings (a $200 wager increases the pot by $200); a loss returns half the stake and loses the other half (a $200 wager decreases the pot by $100). Pot changes are subject to the $500–$4,000 limits.
4. For Stages 1–3, the GM presents three questions and records each answer. Two correct answers wins the stage. In Stage 4, the player starts and stops the timer from the Player Console; the readout blinds after five seconds, and stopping between 98 and 102 seconds wins. The GM can monitor the timer but cannot control it.
5. The wager is settled once per stage. The player advances from the result screen.

## Connecting separate devices

The app is preconfigured to use Supabase Realtime. The game does not need database tables or the database password. Both devices connect to the same project automatically; the player link pairs them by room ID.

The publishable key is embedded in the public page and is intended for browser use. Never put a Supabase secret or service-role key in the page. Game state is sent over a public Realtime room, so anyone with the room link can join; do not use it for sensitive information.

The **Connect Devices** panel can override the project settings for a browser. Use the same Project URL and publishable key on both devices if you change the defaults.

## GM music cues

The Game Master can play each cue from its YouTube source or choose an audio file stored on the GM device. Local audio is clipped to the cue length and is not uploaded, saved, or sent to the player. Choose the file again after refreshing the page. Some YouTube videos disallow embedded playback, so use the local-file option for those cues.

Use the **Background music** button in the top bar to start or stop the licensed MP3 track (`background-music.mp3`). It starts only after a click, opens with a short synthesized drumroll, and lowers while a quiz cue plays. The GM sound-effect buttons now use layered synthesized tones and percussion for more dramatic cues. Selecting or playing a GM music cue, or toggling the background music, animates a short sound-status banner on the player's console without revealing the song title.

## Project page

https://jessieistheway.github.io/Testing/
