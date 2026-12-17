# Eclipse Four

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

> **Two ways in.** For the full exercise, follow section 00 from an empty directory. To use the prepared workspace, read 00.1, then run the commands below from this guide’s folder. Use a fresh destination. This replaces the setup in 00.2 and 00.3.
>
> ~~~bash
> cp -R starter eclipse-four
> cd eclipse-four
> npm ci
> npm test && npm run build && npm start
> ~~~
>
> Visit http://127.0.0.1:4361/ and press **Make a prediction**. Stop with Ctrl+C. Start section 01 from inside `eclipse-four`. When a step says to create a file that already exists, replace the starter contents completely. Keep any code the guide tells you to append. The starter test only checks the installation.

**Code Come Up · Build 01 · A four-in-a-row game in MambaScript and Kofu**

Gold has one move to win. Which column would you pick?

![Gold to play after ten moves. The first four columns are partly filled.](images/before.png)

Give yourself a second. A piece can only land on the floor or on another piece. Can you point to the square where yours will stop?

By the end, you’ll have a game two people can play on one phone, a way to replay an entire match in one line of code and a folder you can put on a web server. We’ll come back to this exact position once the board works.

## 00 / Set up your workspace

### 00.1 / Before you begin

You can follow this if you’ve used a function and an array. An array is an ordered list. Our list will hold the contents of every square, including the empty ones.

Use a Linux terminal with **Bash, Node.js 24 and npm 11**, an editor and a browser. For the local deployment check we’ll use Python 3 as a static file server. All the game logic and interface behavior are MambaScript. Kofu draws the board. HTML gives it a home and CSS draws the pieces.

~~~bash
node --version
npm --version
python3 --version
~~~

The rehearsal used Node 24.13.0 and npm 11.6.2. If a command is missing, install that tool before continuing. Give yourself a clean window in VS Code. Enable the MambaScript and Kofu extensions if you want their highlighting and snippets. You can type every line without them.

Point at a column on the opening board. Trace the fall with your finger before you decide whether it wins.

### 00.2 / Start with an empty folder

From the parent folder where you keep projects, run this once. If you downloaded the reading guide, keep it beside this new project.

~~~bash
mkdir eclipse-four &&
cd eclipse-four &&
npm init -y &&
npm install --save-exact mambascript@2.0.4 @codecomeup/kofu@2.0.4 esbuild@0.25.12 &&
mkdir src public &&
printf 'node_modules/\nbuild/\npublic/game.js\n' > .gitignore
~~~

Open the **eclipse-four** folder in your editor. Stay in that folder for every terminal command unless a step explicitly says otherwise. Keep `package-lock.json` so another person can install the same versions.

### 00.3 / Give npm three jobs

~~~bash
npm pkg set 'scripts.test=mamba --strict test.mamba' 'scripts.build=mamba --strict -c --esm src/rules.mamba src/game.mamba -o build && esbuild build/game.js --bundle --minify --outfile=public/game.js' 'scripts.start=esbuild --servedir=public --serve=127.0.0.1:4361'
npm pkg get scripts
~~~

Look for `test`, `build` and `start`. We’ll run them as we finish each part. The compiler reads the two files in `src` and writes JavaScript modules to `build`. Then esbuild packs those modules and Kofu into the single script the browser loads.

Here’s the shape of the project **after** the first successful build. You’ll write five files. npm and the build command handle the rest.

~~~text
eclipse-four/
  package.json
  package-lock.json
  .gitignore
  src/
    rules.mamba      ← legal moves and winning lines
    game.mamba       ← Kofu component
  test.mamba         ← matches we can replay
  build/
    rules.js         ← generated
    game.js          ← generated
  public/
    index.html
    style.css
    game.js          ← generated bundle
~~~

## 01 / Make gravity work

### 01.1 / Number the board

Draw eight columns and six rows. Number the squares from 0 through 47, reading from left to right. A player calls out “column four.” The computer counts 0, 1, 2, 3. That makes the fourth column index **3**.

![Column four has Gold at 43 and Aqua at 35. Scan upward by eight to find the first open slot at 27.](images/gravity.svg)

The floor is row 5. Skip five complete rows and move three places to the right. That’s `5 × 8 + 3 = 43`. The square directly above 43 has the same column in the previous row, so its address is `43 − 8 = 35`.

**Try it before typing.** If the first two drops both go in column one, where does the third land? Start at 40, move to 32 and stop at 24.

### 01.2 / Find the landing square

Create **src/rules.mamba**. This is the first of three blocks for the same file. Use two spaces for each level of indentation.

~~~mamba
# Index 0 is the top left. Index 47 is the bottom right.
width = 8
height = 6

fresh = ->
  cells: Array(width * height).fill 0
  turn: 1
  won: []
  draw: no
  last: -1

landing = (cells, col) ->
  return -1 unless Number.isInteger(col) and 0 <= col < width
  slot = (height - 1) * width + col
  while slot >= 0
    return slot if cells[slot] is 0
    slot -= width
  -1
~~~

`fresh()` makes a new board every time. Each 0 is empty, 1 is Gold and 2 is Aqua. `last` starts at −1 because 0 already belongs to a real square. `won` will hold the addresses we need to highlight.

Read `landing` aloud. Reject an invalid column. Begin on the floor. If that square is empty, give its address back. Otherwise, go up one row. If we walk off the top, −1 tells the caller there’s nowhere to play.

**Check it now.** Temporarily append these four lines at the left margin of the same file.

~~~mamba
sample = fresh()
sample.cells[43] = 1
sample.cells[35] = 2
present landing(sample.cells, 3)
~~~

~~~bash
npx --no-install mamba --strict src/rules.mamba
~~~

Expect **27**. Change the last argument from 3 to 4. Now you’re one column over and should get **44**. Delete those four temporary lines and save. Leave `landing` in place.

## 02 / Decide who won

### 02.1 / Look both ways

Suppose Gold has pieces in columns 1, 2 and 4 on the floor. Drop in column 3. If you only look to the right, you see one neighbor. If you only look to the left, you see two. The new piece connects all three.

![Four axes cross the latest drop. Across changes only the column. Down changes only the row. Diagonals change both.](images/rays.svg)

A **ray** is one walk in one direction. Start next to the latest piece and collect matching neighbors until a different square or an edge stops you. Each pair of steps in the picture gives a change in row and column. Negate both numbers to walk back the other way.

Append this second block to **src/rules.mamba** at the left margin, leaving a blank line above it.

~~~mamba
# Walk away from the new piece until the color changes or we hit an edge.
ray = (cells, slot, dr, dc) ->
  row = Math.floor(slot / width) + dr
  col = slot % width + dc
  hits = []
  while 0 <= row < height and 0 <= col < width
    index = row * width + col
    break unless cells[index] is cells[slot]
    hits.push index
    row += dr
    col += dc
  hits

winningLine = (cells, slot) ->
  forEvery [dr, dc] in [[0, 1], [1, 0], [1, 1], [1, -1]]
    before = ray cells, slot, -dr, -dc
    after = ray cells, slot, dr, dc
    run = before.reverse().concat [slot], after
    return run if run.length >= 4
  []
~~~

`Math.floor(slot / width)` recovers the row. The remainder `slot % width` recovers the column. Checking both keeps a line from wrapping around the board. Squares 39 and 40 are consecutive in memory, yet one is on the far right and the other is on the far left.

For the gap in column 3, the new square is 42. The left walk returns `[41, 40]` and the right walk returns `[43]`. Reverse the left walk, insert 42 and join the right walk. Now we can light up `[40, 41, 42, 43]`. A longer line counts too. We stop at the first winning axis so a double win highlights one line.

### 02.2 / Finish one turn

Append the final block to **src/rules.mamba**. Save the file.

~~~mamba
play = (game, col) ->
  return game if game.draw or game.won.length
  slot = landing game.cells, col
  return game if slot < 0
  cells = game.cells.slice()
  cells[slot] = game.turn
  won = winningLine cells, slot
  draw = won.length is 0 and not cells.includes(0)
  turn = if won.length or draw then game.turn otherwise 3 - game.turn
  {cells, turn, won, draw, last: slot}

share {width, height, fresh, landing, winningLine, play}
~~~

The order matters. First we check whether play has ended or the lane is full. In either case we give back the same game. A rejected move costs nothing. For a legal move, `slice()` makes a copy so the previous board stays intact.

A final drop can fill the board **and** win. We check the line first. Only a full board without a line is a draw. While play continues, `3 − 1` gives player 2 and `3 − 2` gives player 1. On a win we keep the winner’s number for the message.

`share` makes the listed names available to other files. Read more about [conditions](https://mambascript.org/docs/basics/if-unless-otherwise/) and [loops](https://mambascript.org/docs/basics/forevery/).

### 02.3 / Replay a match in one line

Create **test.mamba** beside `package.json`. Read `1828483` as turns. Gold plays 1, Aqua plays 8, Gold plays 2, Aqua plays 8 again. Keep going. Where’s the gap on the floor?

~~~mamba
grab assert from 'node:assert/strict'
grab {fresh, play, landing, winningLine} from './src/rules.mamba'

# Each digit is the column label the players see.
replay = (moves) ->
  game = fresh()
  forEvery label in moves.split ''
    game = play game, Number(label) - 1
  game

start = fresh()
assert.equal landing(start.cells, 0), 40
first = play start, 0
assert.equal start.cells[40], 0
assert.equal first.cells[40], 1
assert.equal first.turn, 2
assert.equal landing(first.cells, 0), 32
forEvery bad in [-1, 8, 1.5, '2']
  assert.equal play(start, bad), start
full = replay '111111'
assert.equal play(full, 0), full
assert.equal play(full, 1).cells[41], 1
present 'Gravity and turns passed'

# Try a win in the middle, a vertical win and both diagonals.
forEvery moves in ['1828483', '1212121', '12234334484', '87765665515']
  end = replay moves
  assert.equal end.won.length, 4
  assert.equal end.turn, 1
  assert.equal play(end, 7), end
assert.equal replay('18182838').turn, 2
assert.equal replay('18182838').won.length, 4
assert.equal replay('182748573').won.length, 5
edge = fresh().cells
edge.fill 1, 38, 42
assert.deepEqual winningLine(edge, 39), []
present 'Four directions, both players and edges passed'

# Alternate pairs across each row. Invert the pattern on the next row.
tie = replay '133333344444477777788888811111222222555555666666'
assert.equal tie.draw, yes
assert.equal play(tie, 0), tie
present 'Draw passed'
~~~

~~~bash
npm test
~~~

You should see all three lines below the npm heading.

~~~text
Gravity and turns passed
Four directions, both players and edges passed
Draw passed
~~~

We can test an entire match before drawing a single button. The replay helper subtracts one from **each visible label**. Inside the game, every function already uses zero-based columns.

**Make a test fail on purpose.** Change the expected first landing from 40 to 41. Run `npm test` and find the actual and expected numbers in the assertion. Restore 40 and run it again. If you get stuck on a diagonal, read the digits one at a time and stack them on paper.

## 03 / Put the board on screen

### 03.1 / Give Kofu a place to draw

Create **public/index.html**.

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Eclipse Four · Code Come Up</title>
  <link rel="stylesheet" href="./style.css">
  <script src="./game.js" defer></script>
</head>
<body>
  <div id="app"></div>
</body>
</html>
~~~

The browser reads the page and creates the element with the ID `app`. The `defer` attribute lets the browser finish parsing the HTML before the game script looks for that element. The relative links keep working if you serve the game under a subfolder.

### 03.2 / Make each column a button

Create **src/game.mamba**. Notice the import ending in `./rules.js`. The test runner loads `rules.mamba` directly. The browser build resolves the compiled modules side by side inside `build`. You don’t create either JavaScript file by hand.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, div, h1, p, span, button} from '@codecomeup/kofu/view'
grab {fresh, play, width, height} from './rules.js'

names = ['empty', 'Gold', 'Aqua']

blueprint Match inheritsFrom Komponent
  state: -> fresh()

  message: ->
    game = @state
    return 'Draw. Board full.' if game.draw
    player = names[game.turn]
    return "#{player} wins!" if game.won.length
    "#{player} to play"

  column: (col) ->
    game = @state
    blocked = game.draw or game.won.length > 0 or game.cells[col] isnt 0
    squares = (r * width + col forEvery r in [0...height])
    contents = squares.map((i) -> names[game.cells[i]]).join ', '
    attrs =
      disabled: blocked
      'aria-label': "Column #{col+1}, top to bottom, #{contents}"
      onclick: => @setState play(@state, col)
    button '.lane', attrs, =>
      span '.number', String(col+1)
      forEvery i in squares
        style = "slot #{names[game.cells[i]]}"
        style += ' win' if i in game.won
        style += ' last' if i is game.last
        span {className: style}, ''

  present: ->
    main =>
      p '.brand', 'CODE COME UP   /   01'
      h1 'Eclipse Four'
      p '.hint', 'Pick a column. Line up four across, down or diagonally.'
      div '.bar', =>
        p {role: 'status', className: names[@state.turn]}, @message()
        button {onclick: => @setState fresh()}, 'New game'
      div '.board', =>
        forEvery col in [0...width]
          @column col
      div '.legend', =>
        span '.Gold', '◆ Gold'
        span 'Two players'
        span '.Aqua', '● Aqua'

mount Match, document.querySelector('#app')
~~~

A Kofu component keeps the current game in `@state`. Its `present` method describes what you see. Read the click handler as a round trip.

~~~text
Pick column 4
      ↓
play(current game, 3)  →  find the landing square and check the line
      ↓
@setState(next game)   →  Kofu calls present to update the board
      ↓
Read the new turn, winning line or draw
~~~

There are eight decisions on a turn, so we make eight buttons. The six squares inside each one describe that column from top to bottom. The first button reads addresses 0, 8, 16, 24, 32 and 40. The label gives a screen reader the same information. A full column becomes unavailable. The separate **New game** button always gets a fresh board.

The arrow `=>` keeps the component as the meaning of `@` inside the callback. See [blueprints](https://mambascript.org/docs/basics/blueprints/), [Kofu components](https://kofu.codecomeup.com/docs/components/) and [events](https://kofu.codecomeup.com/docs/events/).

### 03.3 / Give the two players different shapes

Create **public/style.css**. Gold gets diamonds and Aqua gets circles. Try following one player using shape alone. The outline on the most recent move helps when two people pass a phone back and forth.

~~~css
* { box-sizing: border-box }
body {
  margin: 0; color: #fff7e5; font: 17px/1.45 system-ui;
  background: radial-gradient(ellipse at top, #24243a, #0c0c12 75%);
  min-height: 100vh;
}
main { width: min(94vw, 580px); margin: auto; padding: 3vh 0 }
p, h1 { margin: 0 }
.brand { font: bold 12px monospace; letter-spacing: 3px; color: #ffd875 }
h1 { font-size: clamp(34px, 7vw, 52px); letter-spacing: -.04em }
.hint, .legend { font-size: 15px; color: #c5c4d4 }
.bar, .legend {
  display: flex; align-items: center; justify-content: space-between;
  margin: 14px 0; font-weight: 700;
}
button {
  color: inherit; font: inherit; border: 0; border-radius: 10px;
  background: #343342; padding: 10px 14px; cursor: pointer;
}
button:focus-visible { outline: 3px solid white; outline-offset: 2px }
button:enabled:hover { background: #44425a }
.board {
  display: grid; grid-template-columns: repeat(8, 1fr);
  padding: 1.4%; border: 1px solid #494857;
  background: #222230; border-radius: 18px;
}
.lane {
  display: grid; gap: 5px; padding: 4px 3px 6px;
  background: transparent; color: #d8d7e7; min-width: 0;
}
.lane:disabled { cursor: default }
.lane:disabled .number { opacity: .4 }
.slot {
  display: grid; place-items: center; background: #0f0f19;
  aspect-ratio: 1; width: 100%; border-radius: 23%;
}
.Gold { color: #ffd36a }
.Aqua { color: #5be8d0 }
.slot::before {
  content: ""; width: 65%; aspect-ratio: 1;
  background: currentColor; border-radius: 50%;
}
.empty::before { width: 10%; color: #363645 }
.slot.Gold::before { width: 52%; border-radius: 15%; transform: rotate(45deg) }
.last { box-shadow: inset 0 0 0 2px currentColor }
.win { background: #434358; outline: 2px solid white; outline-offset: -2px }
@media (max-width: 480px) {
  .lane { padding-inline: 1px; gap: 3px }
  .legend { font-size: 13px }
}
~~~

### 03.4 / Build and play

~~~bash
npm test && npm run build && npm start
~~~

Keep that terminal open and visit [127.0.0.1:4361](http://127.0.0.1:4361/). The host is your own computer. This command serves the current files. After editing MambaScript, run `npm run build` in a second terminal in the project folder and refresh the tab.

![Eight numbered columns, six empty rows, Gold to play and a New game button.](images/start.png)

Click column 4 twice. Gold should land on the floor. Aqua should sit right above it. Compare the two addresses to the gravity diagram. Use **New game** to reset.

## 04 / Play the opening position

### 04.1 / Take a turn

With an empty board, click these **column labels** from left to right. The spaces separate turns.

~~~text
1 2 2 3 4 3 3 4 4 8
~~~

![Ten drops. It’s Gold’s turn. Pick the winning column before continuing.](images/before.png)

Pause here. Point to the square where the piece will land and trace its neighbors. Which column wins? Make your move before scrolling.

### 04.2 / Reveal the line

**Column 4 wins for Gold.** Three pieces already occupy the bottom of that column. The fourth lands at index 19. Walk down and left, adding seven each time. You’ll hit 26, 33 and 40. That’s four gold diamonds.

![Gold wins with a diagonal from the lower left to the fourth column. The four winning pieces have white outlines.](images/win.png)

Try another column. The game should stay put. Start again and use Tab to move focus to a column and Enter or Space to play. To try the gap from the earlier example, play `1 8 2 8 4 8 3`. This time the finishing move is in the middle of the winning line.

### 04.3 / Try to break it

Start a fresh game for **each** row.

| Column labels | What should happen |
| --- | --- |
| 1 1 1 1 1 1 | Column 1 locks. Gold can still play column 2. |
| 1 2 1 2 1 2 1 | Gold wins vertically. |
| 1 8 1 8 2 8 3 8 | Aqua wins in column 8. |
| 8 7 7 6 5 6 6 5 5 1 5 | Gold wins on the other diagonal. |
| 1 8 2 7 4 8 5 7 3 | One drop connects five gold pieces. |

Shrink the browser to phone width. For the first row, finish by playing column 2. All eight columns should fit and the message should switch to Aqua.

![Phone layout after filling the first lane and placing a gold diamond in the second.](images/phone.png)

### 04.4 / Practice on your own

Replace “Two players” with a move counter. Start at 0, reach 6 when the first lane locks and reset to 0 on **New game**. Can you do it without adding another value to the state?

**Check your idea after trying.** Every occupied square represents one legal move. In `src/game.mamba` replace just the line containing `span 'Two players'` with the two lines below, keeping the same indentation level as its neighbors.

~~~mamba
        moves = @state.cells.filter((cell) -> cell isnt 0).length
        span "#{moves} moves"
~~~

Run `npm run build`, refresh and try the first row again. A click on a disabled lane should leave the counter at 6. For a second challenge, make the label read “1 move” on the first turn. Restore the original line and rebuild if you want the screenshots to match exactly.

## 05 / Ship the game

### 05.1 / Rehearse from a clean directory

Stop the local server with **Ctrl+C**. Save all files. From the project root, run this block in Bash. It copies only the three files your browser needs to a new, temporary folder and starts a second server there.

~~~bash
npm test && npm run build &&
preview=$(mktemp -d) &&
cp public/index.html public/style.css public/game.js "$preview/" &&
ls -1 "$preview" &&
python3 -m http.server 4362 --bind 127.0.0.1 --directory "$preview"
~~~

Visit [127.0.0.1:4362](http://127.0.0.1:4362/) and repeat the winning moves. Reload. An empty board is correct. All game state lives in this tab. Two people pass the same device, and a second browser starts an independent match. Stop the preview with **Ctrl+C**.

### 05.2 / Put it on a server

For a public URL, use a **new hostname** you control, pointed at a Linux VM with SSH access, sudo, Nginx, Certbot and its Nginx plugin already set up. Allow HTTP and HTTPS to reach that VM. If you already have a static host, upload the same three files together to its document root and skip to the next check.

On your **computer**, replace the two example values below. Use a host without an existing game directory or site configuration. Keep credentials private.

~~~bash
remote='your-user@your-server'
site='four.example.com'
ssh "$remote" "mkdir eclipse-four-upload" &&
scp public/index.html public/style.css public/game.js "$remote:eclipse-four-upload/" &&
ssh -t "$remote" "sudo mkdir /var/www/$site && sudo install -m 644 eclipse-four-upload/* /var/www/$site/"
~~~

If either directory exists, stop and inspect it. The commands assume a fresh destination. Now connect to the VM.

~~~bash
ssh "$remote"
~~~

On the **VM**, enter the same real hostname again. These commands assume the Debian or Ubuntu Nginx layout with `sites-enabled` included. This block listens for IPv4 traffic. If your hostname also has an AAAA record pointing here, add `listen [::]:80;` directly below `listen 80;` on an IPv6-enabled host. The backslashes preserve the Nginx variables when Bash writes the file.

~~~bash
site='four.example.com'
sudo test ! -e "/etc/nginx/sites-available/$site" &&
sudo test ! -e "/etc/nginx/sites-enabled/$site" &&
sudo tee "/etc/nginx/sites-available/$site" >/dev/null <<NGINX
server {
    listen 80;
    server_name $site;
    root /var/www/$site;
    index index.html;
    location / {
        try_files \$uri \$uri/ =404;
    }
}
NGINX
~~~

If either configuration file already exists, stop and use another hostname. Read the file you just created and look for your hostname and the literal `$uri`.

~~~bash
sudo cat "/etc/nginx/sites-available/$site"
~~~

Check the output before proceeding. Then run this separate block.

~~~bash
sudo ln -s "/etc/nginx/sites-available/$site" "/etc/nginx/sites-enabled/$site" &&
sudo nginx -t && sudo systemctl reload nginx
~~~

Wait for a successful configuration test and reload. Verify that the HTTP page shows **Eclipse Four** before requesting HTTPS. Complete the Certbot prompts privately.

~~~bash
page=$(curl -fsS "http://$site/") &&
grep -F '<title>Eclipse Four · Code Come Up</title>' <<<"$page" &&
sudo certbot --nginx -d "$site"
~~~

### 05.3 / Check the URL a viewer will use

From any Bash terminal with curl, set `site` to the actual hostname serving your files. This works for the VM and for a static host serving from the site root. If you used a subfolder, include it after the hostname. Leave off the trailing slash.

~~~bash
site='four.example.com'
curl -fsSI "https://$site/"
curl -fsSI "https://$site/style.css"
curl -fsSI "https://$site/game.js"
~~~

Expect a 200 response for each file. Open your actual HTTPS address on a phone using mobile data. Play `1 2 1 2 1 2 1`, confirm a vertical win and start another game. That’s the shot to close on. The URL works away from your development machine, the board fits and both people can play.

## 06 / If something goes wrong

| Symptom | First check |
| --- | --- |
| npm can’t find a script | Run `pwd` and `npm pkg get scripts`. Use the folder with the package file you just edited. |
| Test cannot find the rules | Check the relative path `./src/rules.mamba` in the root test file. |
| Build cannot resolve the rules | Check `./rules.js` in the component and make sure the compiler command includes both source files. |
| A move connects across opposite edges | Check both bounds in `ray` and run the edge test again. |
| A full column takes a turn | Reject −1 before copying the board or switching players. |
| Blank page | Check the console and network panel. Verify `game.js` is in `public`, the script has `defer` and the target ID is `app`. |
| My edit disappeared | Edit the original MambaScript file, rebuild and refresh. Generated files are replaced on every build. |
| Public page looks different | Check all three HTTPS URLs and compare the served filenames with the clean preview. |

**One last question.** If you could save a finished game as a text message, what would you send? Try sending the eleven column numbers from the opening round to someone else. They can recreate the board, turn by turn, with the exact same rules.
