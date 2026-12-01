# shenna_Angelyn
# Treasure Hunt Island

A child-friendly 50-level browser game about Data Structures and Algorithms.

## Files
- `index.html` — game screens and page structure
- `style.css` — responsive design and island visuals
- `script.js` — questions, hints, scoring, level progression, and saved progress

## Run the game
1. Extract the ZIP file.
2. Open the `Treasure_Hunt_Island` folder in Visual Studio Code.
3. Open `index.html` in a browser. You can use the VS Code Live Server extension, or double-click `index.html`.

## How to play
1. Enter your explorer name.
2. Select an unlocked island and start its next available level.
3. Choose an answer and select **Check Answer**.
4. A correct answer awards 10 knowledge coins and unlocks the next level. Clear all 10 levels on an island to move onward.
5. Use **Show hint** whenever you want a clue.

Your progress is saved in your browser using local storage. Use **New Player** on the island map to start a fresh adventure under another name; previous player scores remain on the local leaderboard. Use **Reset** to clear the saved adventure and leaderboard.

## Notes
- The game contains 50 unique questions and a hint for every question.
- The game does not show an answer key or solution list.
- The artwork is created with CSS and emoji so the project runs without an asset folder or external game engine.
- Internet is only needed to load the optional Nunito font; the game itself runs locally.


## Install on a phone (PWA)
This folder now includes Progressive Web App (PWA) support. It can be installed from a supported browser after the game is hosted on an **HTTPS** website. It is not automatically published to Google Play.

1. Open the folder in Visual Studio Code.
2. For local testing, run it through a local web server (for example, VS Code Live Server). Service workers work on `localhost` or HTTPS, not by opening the HTML file directly.
3. To install on a phone, upload the folder to an HTTPS web host, then open its game link in Chrome (Android) or a supported browser. Use the browser menu's **Install app** or **Add to Home screen** option.
4. The game can then launch from the phone's home screen and cache its files for offline play after the first successful load.

The in-game **Install App** button appears when the browser offers the install prompt. On browsers that do not expose that prompt, use the browser menu. This PWA is separate from Google Play publishing; Play Store distribution requires an Android package and Play Console submission.
