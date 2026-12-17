# 2 Year Code Odyssey Files

![2 Year Code Odyssey from Code Come Up by Big Poppa Code](art/odyssey.svg)

Where would you drop the winning piece? If you unfollow somebody, what happens to the reply you left on their post? If two people book the same room at the same time, who gets the keys?

Here are 40 chances to make a prediction, build the software and find out. Write the rules in **MambaScript**, put them on screen with **Kofu**, and bring in **Wardell** when two people need to agree about what happened.

**New to the stack?** Try the [Bookmarks pilot](https://github.com/arthurbernierjr/bookmarks-starter) for an end-to-end introduction, or start with [Eclipse Four](01-eclipse-four/). Want a short exercise? [Double Take](11-double-take/) starts with two paper Suns and a very easy way to cheat.

## Run a finished project

Use a current browser, Git, Bash, Node.js 24 and npm 11. Some guides use Python 3 for a static preview. The tutorials use MambaScript and Kofu 2.0.4 with a local compiler in each project. You can leave your global tools alone.

~~~bash
git clone https://github.com/bigpoppacode/2-year-code-odyssey-files.git
cd 2-year-code-odyssey-files/11-double-take/completed
npm ci
npm test
npm run build
npm start
~~~

Open [the local game](http://127.0.0.1:4445/). Pick **1** twice. One Sun stays up and the counter stays at zero. Pick **8** to score. Stop the server with **Ctrl+C**. To run another finished build, open its `completed` folder and use those same four npm commands. Each guide names the address.

## Build one yourself

1. Open a project’s README from the index. Look at the first screenshot and answer the opening question before you read the explanation.
2. Choose the path in the guide. Builds 01–11 let you start in an empty folder or use the included **starter**. In later builds the starter carries more of the setup so you can focus on the new problem. Keep a fresh copy before editing.
3. Follow the code blocks in order. Preserve spaces at the start of each line. Read a failing test before you fix it. Rebuild after editing a browser module and refresh the page. Some projects also rebuild on start.
4. Compare the behavior with the proof in the guide. A green test alone can miss a blank browser or a misleading label. Try the challenge, then compare your files with **completed**. Both folders are standalone projects, each with its own lockfile.
5. Rehearse the release step. Static games can run from a folder of files. A shared board needs a running server. Closing a browser tab and stopping a server are two different tests of persistence.

Use invented data, disposable demo credentials and media you have permission to share. Keep classroom servers on loopback. Anyone who can choose a demo identity can play that role. Treat local rehearsals as learning exercises. For an upload or capture, select a harmless practice file or share a single empty tab. Stop sharing when you finish.

## Choose a path

- **First afternoon** · Try the Calculator, Memory Card Game and Markdown Editor. Notice which values stay on screen when you click a second time.
- **Game night** · Start with Snake, then compare the clocks in Brick Breaker and the focus timer. Finish with Chess and ask which rules you would trust to a library.
- **Full stack** · Go from the URL Shortener to Friends Only and Dayline. Try appointments, ticket admission and rentals with two tabs. Move the decision that matters to the server.
- **Tools and media** · Start with the Music Player. Take a drawing to the screen recorder, then find out what a saved video reference actually stores.

## Project index

Use the numbers for reading order. Each lesson stands on its own. The last column gives you a result to reproduce before you move on.


### 01–10 · Your first ten builds

| No. | Project | What to try |
|---|---|---|
| 01 | [Eclipse Four · Four in a row](01-eclipse-four/) | Finish the diagonal on move eleven, then restart. |
| 02 | [Calculator](02-calculator/) | Type 123, delete the 3 and multiply what’s left by 5. Look for 60. |
| 03 | [Weather App](03-weather/) | Find two cities with the same name and switch the selected forecast from Celsius to Fahrenheit. |
| 04 | [URL Shortener](04-url-shortener/) | Open one short link twice in another browser and show the counter advance. |
| 05 | [Facebook-Style Social Network](05-friends-only/) | Publish a friends-only status, accept the request and leave a comment as the second user. |
| 06 | [Snake](06-night-orchard/) | Eat twice, turn a corner and hit a wall. Show the final length. |
| 07 | [Music Player](07-side-a/) | Queue two local tracks, seek to the middle of one and skip to the next. |
| 08 | [Expense Tracker](08-pocket-ledger/) | Edit a $9 lunch to $12. Check the month and food totals each rise by $3. |
| 09 | [Tic-Tac-Toe](09-match-point/) | Set up a human threat and watch the computer block it when it has no winning move. |
| 10 | [Twitter-Style Microblog](10-dayline/) | Follow a writer, read their post, unfollow and reload the feed. |

### 11–20 · State, identity and shared data

| No. | Project | What to try |
|---|---|---|
| 11 | [Memory Card Game](11-double-take/) | Click a card twice. Match it with its actual partner and finish the board. |
| 12 | [Markdown Editor](12-markdown/) | Type a heading and a list. Save the Markdown and reopen the source. |
| 13 | [Trello-Style Kanban Board](13-kanban/) | Move a card into the middle of Done and reload. |
| 14 | [Real-Time Chat App](14-chat/) | Put two tabs in one room and a third elsewhere. Verify who receives a message. |
| 15 | [Instagram-Style Photo App](15-photo-feed/) | Post a picture in one account and like it in another. Refresh the profile. |
| 16 | [Word Guessing Game](16-word-guessing/) | Use APPLE as the answer and ALLEY as the guess. Only one L should earn a yellow clue. |
| 17 | [Typing Speed Test](17-typing/) | Wait before the first key, mistype one letter and fix it. Show when the clock started. |
| 18 | [Appointment Booking App](18-appointments/) | Reserve a time, check availability from a second browser and cancel the booking. |
| 19 | [Job Board](19-jobs/) | Filter to open remote roles, close one and run the search again. |
| 20 | [Online Store](20-store/) | Place a two-item practice order. Match the total on the receipt to the seller’s order. |

### 21–30 · Motion, media and live decisions

| No. | Project | What to try |
|---|---|---|
| 21 | [Brick Breaker Game](21-brick-breaker/) | Bounce off a side, lose a life and break the final brick. |
| 22 | [Drawing App](22-drawing/) | Draw two strokes, undo the last one and open the exported PNG. |
| 23 | [Recipe Finder](23-last-crumb/) | Give the app eggs and bread. Show one recipe you can make and one missing milk. |
| 24 | [Restaurant Ordering App](24-restaurant/) | Send two meals with different customizations and mark just one ready. |
| 25 | [Dating App](25-dating/) | Use two fictional accounts. Show chat becoming available only after the second like. |
| 26 | [Sudoku](26-sudoku/) | Enter a number that breaks a box rule without duplicating its row or column. |
| 27 | [Screen Recorder](27-take-two/) | Share a test tab, stop from the browser control and play the downloaded clip. |
| 28 | [Live Polling App](28-live-poll/) | Vote from two phone-sized browser sessions and watch the chart change without reloading. |
| 29 | [File Sharing App](29-short-lease/) | Download a test file in a second browser, revoke its link and retry. |
| 30 | [YouTube-Style Video Site](30-frame-club/) | Search for an uploaded clip by title and find it again in Watch Later. |

### 31–40 · Rules, time and concurrency

| No. | Project | What to try |
|---|---|---|
| 31 | [Minesweeper](31-minefield/) | Reveal one safe region and stop at numbered neighbors. |
| 32 | [Password Generator](32-paper-key/) | Generate a disposable example offline and check its length and allowed characters. |
| 33 | [Event Ticketing App](33-front-row/) | Scan a practice ticket twice. The second scan should show the first admission. |
| 34 | [Multiplayer Trivia Game](34-after-eight/) | Answer once on time and once late. Reveal the correct answer before the scores. |
| 35 | [Reddit-Style Forum](35-nested-forum/) | Reply to a comment and change sort order. Keep the reply with its parent. |
| 36 | [Chess Game](36-chess/) | Play f3, e5, g4, Qh4. Confirm the checkmate message and lock the board. |
| 37 | [Pomodoro Timer](37-timer/) | Switch tabs during a short timer and compare the remaining time with a clock. |
| 38 | [Invoice Generator](38-ink-ledger/) | Bill two hours at $50, record $40 paid and show the $60 balance in print preview. |
| 39 | [eBay-Style Auction Site](39-last-call/) | Submit two practice bids and reject a third that arrives after closing. |
| 40 | [Airbnb-Style Rental Site](40-rentals/) | Reserve two nights and show another guest the dates that remain open. |

## Keep the docs open

[MambaScript language](https://mambascript.org/docs/reference/) · [Kofu components](https://kofu.codecomeup.com/docs/components/) · [Wardell server](https://wardell.codecomeup.com/) · [Code Come Up lessons](https://codecomeup.com/learn/)

If a step fails, open an issue with the build number, step heading, expected result, actual result and first relevant error. Include your Node version. Remove credentials, private URLs, personal files and session tokens before posting.

Code Come Up by [Big Poppa Code](https://bigpoppacode.io/). The projects use original names and examples. Product references describe familiar features. These exercises have no affiliation with the referenced companies.

## When the result looks wrong

**The terminal passes and the browser shows yesterday’s version.** Make sure your current directory contains the package you edited. Stop the process, run `npm run build` and start it again. Reload the address printed by that project. Check the browser’s Network panel for a missing script. The source belongs under `src`. The build writes the browser bundle.

**A second tab already knows who I am.** Try a fresh browser profile or a private window. A duplicated tab can start with a copy of the original tab’s session. Check the name on both screens before you decide that a permission check failed.

**The demo remembers an earlier run.** Reloading the browser, closing a tab and stopping Node have different effects. A board stored in local storage can survive all three. SQLite projects can reopen an old file. Use the guide’s fresh-file or reset instructions. Preserve the first run if you want to compare it later.

**I want to try a phone layout.** Open your browser’s responsive view on the computer that started the project. The address 127.0.0.1 means the device you’re using. On a phone it points to that phone. For a local two-player test, use two independent browser sessions on the same machine, then set each viewport to phone width.

**The browser blocked a recording.** Return to the lesson’s local address. Choose a single practice tab in the browser prompt. Canceling is one of the states the recorder needs to handle. If the browser offers no tab picker, try desktop Chromium. Never choose an entire screen that contains personal information.
