# Match Point

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

> **Two ways in.** For the full exercise, follow section 00 from an empty directory. To use the prepared workspace, read 00.1, then run the commands below from this guide’s folder. Use a fresh destination. This replaces the setup in 00.2 and 00.3.
>
> ~~~bash
> cp -R starter match-point
> cd match-point
> npm ci
> npm test && npm run build && npm start
> ~~~
>
> Visit http://127.0.0.1:4425/ and press **Make a prediction**. Stop with Ctrl+C. Start section 01 from inside `match-point`. When a step says to create a file that already exists, replace the starter contents completely. Keep any code the guide tells you to append. The starter test only checks the installation.

**Code Come Up · Build 09 · Build Tic-Tac-Toe in MambaScript and Kofu**

I’m X. I’ve already picked out where I’m putting my next mark. If you’re O, are you going to stop me?

![O owns 1 and 7. X owns 2, 3 and 5. The computer has one move.](images/decide.png)

Point to the square you’d play. Now cover the middle column with your hand. Did your answer change?

We’ll teach the computer to recognize a threat. Then we’ll catch it being so worried about us that it gives away a turn. The entire fix fits on one line.

## 00 / Get ready to play

### 00.1 / Set up the puzzle

Draw a grid on paper and number the squares like a phone keypad, 1–3 across the top, 4–6 across the middle and 7–9 along the bottom. Take turns placing **X5, O1, X3, O7, X2**. Each pair names a mark and a square. A line of three matching marks wins. Nobody can move twice in a row.

To try the puzzle, run **completed/** using the instructions in the root README. Start in **Computer** mode. Click **5**, **Play computer move**, **3**, **Play computer move**, **2**. Leave the board there. We’ll return to that position in 04.2.

By the end you’ll be able to turn a list of moves into a board, make an opponent choose between two good moves and keep score across rounds. Both players use the same device. We’ll ship the game as three static files.

### 00.2 / Start from an empty folder

Use a Bash terminal, your editor and a browser. I tested Node.js 24.13.0 and npm 11.6.2 on Linux. Python 3 serves the final three files during the deployment rehearsal.

~~~bash
node --version
npm --version
python3 --version
~~~

Start in a directory without a `match-point` folder. Get online and run this once. The `&&` between commands stops the sequence if a command fails.

~~~bash
mkdir match-point &&
cd match-point &&
npm init -y &&
npm install --save-exact mambascript@2.0.4 @codecomeup/kofu@2.0.4 esbuild@0.25.12 &&
mkdir src public &&
printf 'node_modules/\nbuild/\npublic/app.js\n' > .gitignore
~~~

Open **match-point** in the editor. Keep the terminal in that folder. Save both package files. A teammate with a copy of the finished project can run `npm ci` to install the same versions.

### 00.3 / Set the three commands

~~~bash
npm pkg set 'scripts.test=mamba --strict test.mamba' 'scripts.build=mamba --strict -c --esm src/game.mamba src/app.mamba -o build && esbuild build/app.js --bundle --minify --outfile=public/app.js' 'scripts.start=esbuild --servedir=public --serve=127.0.0.1:4425'
npm pkg get scripts
~~~

Read the three scripts back. `test` runs the rules without a browser. `build` compiles two MambaScript files into JavaScript modules, then bundles them with Kofu for the browser. `start` serves the public directory. Wait to run them until the files exist.

~~~text
match-point/
  src/game.mamba     rules and opponent
  src/app.mamba      Kofu screen and clicks
  test.mamba         positions you can replay
  public/index.html  page containing the mount point
  public/style.css   board, marks and scoreboard
  public/app.js      created by npm run build
  build/             intermediate JavaScript
~~~

Use two spaces per indentation level. **Append** means keep what you have, leave a blank line and paste the next block below it. Copy the indentation too. In the web guide each code block has its own copy button. Skip the surrounding fences when reading Markdown.

## 01 / Build a board you can replay

### 01.1 / Number the eight ways to win

Create **src/game.mamba**. Think of a referee running a finger across every row, down every column and along both diagonals. Write down the square numbers their finger passes over.

~~~mamba
# Read squares left to right, starting at 1.
lines = [
  [1,2,3], [4,5,6], [7,8,9],
  [1,4,7], [2,5,8], [3,6,9],
  [1,5,9], [3,5,7]
]

markAt = (index) -> if index % 2 is 0 then 'X' otherwise 'O'
~~~

The first player always uses X. In an array the first move sits at index 0. The remainder after dividing that index by two tells you whose turn it was. Even indices belong to X. Odd indices belong to O.

![The list 5, 1, 3 puts X in the center, O at top left and X at top right.](images/replay.svg)

Try it on paper. Where does the fourth move go if the next value is 7? The index is 3. The player is O. The square is bottom left.

### 01.2 / Read a position

Append to **src/game.mamba**.

~~~mamba
# A round remembers the order of play. Rebuild the board from those moves.
inspectRound = (moves) ->
  cells = Array(10).fill ''
  moves.forEach (square, index) -> cells[square] = markAt index
  forEvery line in lines
    [a,b,c] = line
    if cells[a] and cells[a] is cells[b] and cells[b] is cells[c]
      return {cells, line, result: cells[a], turn: ''}
  if moves.length is 9
    return {cells, line: [], result: 'Draw', turn: ''}
  {cells, line: [], result: '', turn: markAt(moves.length)}
~~~

The list of moves is our record of the round. `cells` is a quick way to look up who occupies a particular square. We leave cell 0 unused so every visible number matches its cell. Ten slots give us indices 0 through 9.

`forEach` hands us the value and then its index. `[a,b,c] = line` gives names to the three squares we’re checking. Imagine leaving out `cells[a] and`. Three empty strings are equal. We’d stop at an empty row before checking the rows below it.

Read the three possible returns aloud. A winner gets a line. A full board without a winner is a draw. Otherwise a player still has a turn. The last expression is the return value when we reach the bottom of the function.

### 01.3 / Protect a turn

Append to **src/game.mamba**.

~~~mamba
# Reject a bad click before it can change the turn.
play = (moves, square) ->
  board = inspectRound moves
  return moves if board.result
  return moves unless Number.isInteger(square) and 1 <= square and square <= 9
  return moves if board.cells[square]
  moves.concat [square]
~~~

Suppose someone taps the center twice. On the second tap, the exact same array comes back. A successful tap returns a new array with one more number. Later we’ll use that difference to decide whether to update the scoreboard.

These functions assume that the moves already recorded were legal. `play` checks each new square as it comes in. We won’t let people type arbitrary histories into the app.

### 01.4 / Find the gap in a line

Append to **src/game.mamba**.

~~~mamba
# Find the empty square in a line. Zero means there is no such move.
finish = (cells, mark) ->
  forEvery line in lines
    ours = line.filter (n) -> cells[n] is mark
    gap = line.find (n) -> cells[n] is ''
    return gap if ours.length is 2 and gap
  0
~~~

Take the diagonal `[3,5,7]` after **X5, O1, X3**. Filtering for X gives `[3,5]`. Finding the first empty square gives 7. Now write an O there. You still count two X marks, but there’s no gap. That’s why the test needs both pieces of information.

Zero means “I couldn’t find a move.” It can’t be mistaken for a playable square. When two lines qualify, whichever appears first in `lines` wins the tie.

### 01.5 / Give O a first draft of a strategy

Append to **src/game.mamba**. Save the file. Leave the checks in this order for now.

~~~mamba
# O looks one move ahead. Break ties in a predictable order.
choose = (moves) ->
  board = inspectRound moves
  return 0 unless board.turn is 'O'
  cells = board.cells
  order = [5,1,3,7,9,2,4,6,8]
  finish(cells, 'X') or finish(cells, 'O') or order.find((n) -> cells[n] is '')

share {markAt, inspectRound, play, finish, choose}
~~~

Read `or` as “take the first usable answer.” A nonzero square ends the search. A zero lets us ask the next question. The first draft checks X’s threat, then O’s opportunity. If both searches return zero, O prefers the center, then corners, then edges. `share` makes those five functions available to other files.

Predict what happens on an empty board if you call `choose([])`. The center is available, but X goes first. O has no permission to move yet.

## 02 / Give the referee some tough calls

### 02.1 / Test a double tap

Make the terminal tall enough to see the actual and expected values near the end of a failed assertion.

Create **test.mamba** at the project root.

~~~mamba
grab assert from 'node:assert/strict'
grab {inspectRound, play, finish, choose} from './src/game.mamba'

# Build rounds through the same guard as a button press.
round = (squares) -> squares.reduce play, []
start = [5]
assert.equal inspectRound(start).turn, 'O'
forEvery bad in [5, 0, 10, 1.5, '3']
  assert.equal play(start, bad), start
assert.deepEqual play(start, 1), [5,1]
assert.deepEqual start, [5]
present 'A move spends exactly one turn.'
~~~

~~~bash
npm test
~~~

Expect **A move spends exactly one turn.** In `round`, `reduce` starts with an empty history, calls `play` with that history and the next square, then carries the returned history into the next call.

`assert.equal` checks whether we got the very same array back for a rejected move. `assert.deepEqual` checks the contents of a newly built array. A rejected click must leave our original move list alone.

### 02.2 / Make the ninth move count

Append to **test.mamba** and save.

~~~mamba
# A final square can still win.
won = round [1,4,2,5,3]
assert.equal inspectRound(won).result, 'X'
assert.deepEqual inspectRound(won).line, [1,2,3]
assert.equal play(won, 7), won
assert.equal inspectRound(round([1,2,3,4,5,6,8,7,9])).result, 'X'
assert.equal inspectRound(round([1,2,3,5,4,6,8,7,9])).result, 'Draw'
present 'Wins, draws and the last square passed.'
~~~

~~~bash
npm test
~~~

Look for **Wins, draws and the last square passed.** In the first nine-move game, square 9 completes the diagonal from 1 through 5. In the second, O owns the center. Both boards are full. Only one is a draw.

**Break it once.** In `inspectRound` cut the two lines starting with `if moves.length is 9` and its indented return. Paste them immediately above `forEvery line in lines` at the same indentation as the loop. Save and run `npm test`. Look for actual `'Draw'` and expected `'X'`. Put those two lines back below the entire loop and above the final object. Save and run `npm test` again. Both checks should pass.

### 02.3 / Check a block before testing a win

Append to **test.mamba**.

~~~mamba
# Only O can ask for a move.
assert.equal choose([]), 0
assert.equal choose(won), 0
assert.equal choose([1]), 5
assert.equal choose([5]), 1
assert.equal choose([5,1,3]), 7
assert.equal finish(inspectRound([5,1,3,7]).cells, 'X'), 0
present 'O opens and blocks.'
~~~

~~~bash
npm test
~~~

The third message should be **O opens and blocks.** Point to 3 and 5 on the paper board. With O in 1, the only way to stop X’s diagonal is 7. The next check confirms that X has no immediate win after O plays there.

Keep this three-message test file for the first browser build. We’ll write the fourth test once we’ve seen the problem.

## 03 / Put the match on screen

### 03.1 / Make a home for Kofu

Create **public/index.html**.

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Match Point · Code Come Up</title>
  <link rel="icon" href="data:,">
  <link rel="stylesheet" href="./style.css">
  <script src="./app.js" defer></script>
</head>
<body>
  <div id="app"></div>
</body>
</html>
~~~

`defer` lets the browser finish reading the HTML before it runs the bundle. By then the element with ID `app` will exist. The relative links also work when the three files share a subfolder on a static host.

### 03.2 / Decide what survives a round

Create **src/app.mamba**.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, section, div, h1, h2, p, span, strong, button} from '@codecomeup/kofu/view'
grab {markAt, inspectRound, play, choose} from './game.js'

fresh = (computer) ->
  computer: computer
  moves: []
  scores: {X: 0, Draw: 0, O: 0}

blueprint Match inheritsFrom Komponent
  state: -> fresh yes
~~~

A `blueprint` describes what each instance of our component will do. Kofu calls `state` for its initial values. `fresh yes` starts a computer match. Scores last until you change modes, reset or reload. This is a good place to ask which button should erase a win.

![After X wins the first round, Next round clears the moves and leaves one point for X. Reset match clears both.](images/score.svg)

The test imports the source file directly. The browser build imports `./game.js` because the compiler will place it beside `build/app.js`. Keep the extension exactly as written.

### 03.3 / Put the point on the right side

Append to **src/app.mamba**, still inside `Match`. Keep the two leading spaces.

~~~mamba
  # Count only the move that ends a round.
  move: (square) ->
    moves = play @state.moves, square
    return if moves is @state.moves
    scores = Object.assign {}, @state.scores
    result = inspectRound(moves).result
    scores[result] += 1 if result
    @setState {moves, scores}

  # A seated player and the computer enter through different doors.
  tap: (square) ->
    return if @state.computer and inspectRound(@state.moves).turn is 'O'
    @move square

  respond: =>
    @move choose(@state.moves) if @state.computer

  mode: (computer) ->
    return if computer is @state.computer
    @setState fresh computer
~~~

`@state` belongs to this match. `@setState` gives Kofu the fields that changed. A legal move replaces the history, copies the scoreboard and adds one point only if this move ends the round. If you added points while drawing the screen, an extra render could score the same win twice.

The board accepts X’s clicks in computer mode. On O’s turn, `respond` lets the computer choose a square. Use that pause to predict the next move. In two-player mode, both players tap the board.

### 03.4 / Connect nine buttons

Append to **src/app.mamba**.

~~~mamba
  # Each button closes over its own square number.
  tile: (square, board, waiting) ->
    mark = board.cells[square]
    hot = if board.line.includes(square) then ' won' otherwise ''
    attrs =
      className: "tile #{mark}#{hot}"
      'aria-label': "Square #{square}, #{mark or 'empty'}"
      disabled: Boolean(mark or board.result or waiting)
      onclick: => @tap square
    button attrs, =>
      span '.number', String square
      if mark
        span '.symbol', mark
~~~

Every call to `tile` gives its click handler a particular square. The fat arrow `=>` keeps `@` connected to the component when the browser calls the handler later. The result is that clicking square 6 calls `@tap 6`, even after the loop has finished.

The text label says both the number and the mark. Disabled squares prevent a second click. The rules still enforce the same restriction outside the browser.

### 03.5 / Leave a record of each move

Append to **src/app.mamba**.

~~~mamba
  # Render the score from the match and the tape from this round.
  tally: (key, label) ->
    div {className: "score #{key}"}, =>
      span label
      strong String @state.scores[key]

  history: ->
    div '.history', =>
      h2 'Move order'
      if @state.moves.length is 0
        p 'X opens. Pick a square.'
      else
        div '.tape', =>
          @state.moves.forEach (square, i) =>
            mark = markAt i
            span {className: mark}, "#{mark}#{square}"

  message: (board, waiting) ->
    return 'Round drawn' if board.result is 'Draw'
    return "#{board.result} wins!" if board.result
    return 'Computer to play' if waiting
    "#{board.turn} to play"
~~~

The move strip preserves each decision. If you meant to demonstrate a block and got a different answer, check the strip from left to right. The marks come from the same `markAt` function that filled the board.

### 03.6 / Bring the pieces together

Append to **src/app.mamba**. The last line starts in column one, outside the blueprint.

~~~mamba
  # Nothing here changes the game. Reading the score is always safe.
  present: ->
    cpu = @state.computer
    board = inspectRound @state.moves
    waiting = cpu and board.turn is 'O'
    main =>
      header =>
        span 'CODE COME UP  /  09'
        span 'TIC-TAC-TOE'
      h1 'Match Point'
      section '.modes', =>
        button {'aria-pressed': cpu, onclick: => @mode yes}, 'Computer'
        button {'aria-pressed': not cpu, onclick: => @mode no}, 'Two players'
      div '.layout', =>
        div '.board', =>
          forEvery square in [1..9]
            @tile square, board, waiting
        section '.panel', =>
          div '.scores', =>
            @tally 'X', 'Player X'
            @tally 'Draw', 'Draws'
            @tally 'O', (if cpu then 'CPU O' otherwise 'Player O')
          h2 '.status', {role: 'status'}, @message board, waiting
          if board.result
            button '.go', {onclick: => @setState {moves: []}}, 'Next round'
          else if cpu
            button '.go', {disabled: not waiting, onclick: @respond}, 'Play computer move'
          @history()
          button '.reset', {onclick: => @setState fresh(cpu)}, 'Reset match'
      p '.note', 'Changing mode or reloading starts a new match.'

mount Match, document.querySelector('#app')
~~~

`present` describes what should be on the page for the current state. The range `[1..9]` includes both ends. When we choose **Next round**, only `moves` changes. When we choose **Reset match**, `fresh` returns a whole new set of starting values.

**Pause before styling.** Check that `mount` is against the left edge, save your work and run `npm run build`. Look for both compiled modules and `public/app.js`. Fix any indentation or import errors before continuing.

### 03.7 / Draw X and O

Create **public/style.css**. The X uses two rotated bars. The O uses a circular inset shadow. The square numbers stay visible after a move so a viewer can follow your explanation. On narrow screens the controls go below the board.

~~~css
:root {
  color-scheme: dark;
  --ink: #111635;
  --paper: #fffae5;
  --x: #ff896c;
  --o: #51efd0;
  --line: #404877;
  font-family: system-ui, sans-serif;
  color: var(--paper);
  background: var(--ink);
}
* { box-sizing: border-box }
body {
  margin: 0;
  min-height: 100svh;
  display: grid;
  place-items: center;
  background: radial-gradient(ellipse at 15% 20%, #212d65, transparent 65%);
}
main { width: min(92vw, 840px); padding: 24px 0 }
header, .scores, .modes, .tape { display: flex; gap: 6px }
header, .score span, .history h2, .number, .tape {
  font: bold 13px/1.3 monospace;
  text-transform: uppercase;
  letter-spacing: .06em;
}
header {
  justify-content: space-between;
  border-top: 3px solid var(--paper);
  padding-top: 10px;
}
header span:last-child { color: var(--o) }
h1 {
  font: italic 1000 clamp(42px, 9vw, 86px)/1 system-ui;
  letter-spacing: -.07em;
  margin: 15px 0 20px;
  text-transform: uppercase;
}
button {
  font: inherit;
  font-weight: 750;
  background: transparent;
  color: inherit;
  border: 1px solid var(--line);
  border-radius: 10px;
  min-height: 44px;
  cursor: pointer;
}
button:focus-visible { outline: 3px solid #ffe06d; outline-offset: 3px }
button:enabled:hover { border-color: var(--paper); filter: brightness(1.16) }
button:disabled { opacity: 1; cursor: default }
.modes button { min-width: 132px }
.modes button[aria-pressed=true] { background: var(--paper); color: var(--ink) }
.layout {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 5%;
  margin-top: 22px;
}
.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  align-self: start;
  gap: 7px;
}
.tile {
  position: relative;
  display: grid;
  place-items: center;
  padding: 0;
  aspect-ratio: 1;
  background: #202957;
  border-radius: 15px;
}
.tile:enabled:hover { background: #2e3c80 }
.number { position: absolute; top: 8%; left: 10%; color: #bac4ec }
.X { color: var(--x) }
.O { color: var(--o) }
.symbol {
  display: block;
  width: 54%;
  aspect-ratio: 1;
  position: relative;
  font-size: 0;
}
.O .symbol { border-radius: 100%; box-shadow: inset 0 0 0 clamp(9px, 1.6vw, 15px) }
.X .symbol::before, .X .symbol::after {
  content: "";
  position: absolute;
  width: 24%;
  height: 120%;
  left: 38%;
  top: -10%;
  background: currentColor;
  border-radius: 50px;
  transform: rotate(45deg);
}
.X .symbol::after { transform: rotate(-45deg) }
.won { background: var(--paper); color: var(--ink) }
.won .number { color: var(--ink) }
.panel { display: flex; flex-direction: column; gap: 15px }
.score {
  text-align: center;
  flex: 1;
  padding: 12px 0;
  border-block: 1px solid var(--line);
}
.score strong { display: block; font: bold 38px/1.2 monospace }
.status { margin: 0; font-size: clamp(22px, 3vw, 30px); letter-spacing: -.04em }
.go { background: var(--o); color: var(--ink); min-height: 52px }
.go:disabled { background: #242c54; color: #b6bfe4 }
.history h2 { margin: 9px 0; color: #bac4ec }
.tape { flex-wrap: wrap; font-size: 16px }
.tape span { border: 1px solid; padding: 5px 7px; border-radius: 5px }
.reset { margin-top: auto }
.note { font-size: 14px; color: #bac4ec; margin: 18px 0 0 }
@media (max-width: 700px) {
  main { max-width: 375px; padding: 12px 0 }
  h1 { margin: 8px 0 12px }
  .modes button { flex: 1 }
  .layout { grid-template-columns: 1fr; gap: 12px; margin-top: 12px }
  .score { padding: 4px 0 }
  .score strong { font-size: 26px }
  .panel { gap: 8px }
  .history h2, .history p { margin: 4px 0 }
  .note { margin-top: 8px; font-size: 12px }
  .tape { gap: 3px; font-size: 13px }
  .tape span { padding: 4px }
}
~~~

### 03.8 / Serve the first version

Save all five files. Run this from the project root.

~~~bash
npm test && npm run build && npm start
~~~

Open [127.0.0.1:4425](http://127.0.0.1:4425/). Use this address for your build. The **Play a round** link opens the finished solution, which already knows how to win the opening position.

![Empty Match Point board with Computer selected, zero scores and X to play.](images/open.png)

If you see a blank screen, check the terminal for the first compiler error. Verify that `public/app.js` exists, then check the browser console. After editing MambaScript, stop the server with **Ctrl+C**, rebuild and start it again. Refresh the page. Starting the server alone serves the previous bundle.

## 04 / Try the decision

### 04.1 / Watch the computer stop you

On **your local build**, refresh. Choose square **5**. The whole board locks. Press **Play computer move** once. Expect O in 1. Choose **3** and pause.

![X owns 3 and 5. O has the top left. Square 7 is empty.](images/threat.png)

Ask which square would win the game for X. Press **Play computer move** once.

![O takes square 7, stopping the diagonal from 3 through 5.](images/block.png)

Look at the move strip. You should have **X5 O1 X3 O7**. Stay on this board for the next step.

### 04.2 / Catch the mistake

Choose **2**. Point down the middle column at 2, 5 and 8. Now point down the left at 1, 4 and 7. Give O one turn with **Play computer move**.

![The first strategy sends O to 8. X can still move.](images/defend.png)

O took **8**. It stopped you, but it could have ended the game. For an optional replay, take **4**, press **Play computer move** for O6 and take **9**. That’s a draw. O missed a guaranteed win. If you see O win immediately, check that you’re on port 4425 and that the first `finish` call in `choose` asks about X.

### 04.3 / Turn the missed win into a failing test

Stop the server with **Ctrl+C**. Append the following to **test.mamba**. Write the decision you wanted the computer to make.

~~~mamba
# Two threats, one turn.
forkInTheRoad = round [5,1,3,7,2]
cells = inspectRound(forkInTheRoad).cells
assert.equal finish(cells, 'X'), 8
assert.equal finish(cells, 'O'), 4
assert.equal choose(forkInTheRoad), 4
finalBoard = inspectRound play(forkInTheRoad, choose(forkInTheRoad))
assert.equal finalBoard.result, 'O'
assert.deepEqual finalBoard.line, [1,4,7]
present 'O takes the win.'
~~~

~~~bash
npm test
~~~

The first three messages should pass. Expect **8 !== 4**. If the comparison scrolls away, check the actual and expected values near the end of the output. Both calls to `finish` passed. Each one correctly found a gap. The mistake was asking the questions in the wrong order.

### 04.4 / Let O win

Before you copy the answer, try rearranging the last expression in `choose`. Can you keep the defensive play from 04.1 while taking the win here?

![Blocking at 8 lets X play again. Winning at 4 ends the round in O’s favor.](images/decision.svg)

**Replace** the single line beginning with two spaces and `finish(cells, 'X') or` in **src/game.mamba**. Keep the two leading spaces and leave the `share` line in place.

~~~mamba
  finish(cells, 'O') or finish(cells, 'X') or order.find((n) -> cells[n] is '')
~~~

~~~bash
npm test && npm run build && npm start
~~~

You should see **O takes the win.** after the original three messages. Refresh [your game](http://127.0.0.1:4425/). Replay **5 → computer → 3 → computer → 2 → computer**. Each “computer” means one press of **Play computer move**. After the last press, move the pointer away and hold the shot. **Next round** appears in the same spot and a second click clears the board.

![O wins down the left column, O’s score is one and Next round is available.](images/win.png)

O still blocked at 7. This time O finished at 4. Try pressing an empty square. The score should stay at one. Keep the match for the next step.

### 04.5 / Beat your own opponent

Choose **Next round**. The board clears and O keeps its point. Play **1 → computer → 9 → computer → 7**. Check that O chose 5 and 3.

Trace the bottom row from 7 to 9. Then trace the left column from 1 to 7. You’ve made a **fork**, two threats with different winning squares. Our opponent checks rows before columns. Press **Play computer move**. It blocks 8. Take **4**.

![X wins on the left after O blocks the bottom. Both players have one point.](images/fork.png)

The match is tied. We taught O to spot what can happen on the next move. The mistake happened earlier, when O gave you the chance to make two threats at once. We’ll come back to that in the closing exercise.

### 04.6 / Pass the device to a friend

Select **Two players**. The scores return to zero. Alternate taps using **1, 2, 3, 5, 4, 6, 8, 7, 9**. No computer button is necessary.

![A full board with no winning line. The draw count is one.](images/draw.png)

Choose **Next round**. This time play **1, 2, 3, 4, 5, 6, 8, 7, 9**. Look for X’s diagonal, one X win and one draw. Choose **Reset match**. All three counts return to zero and you stay in Two players. Refresh to return to Computer.

## 05 / Ship Match Point

### 05.1 / Play from the three public files

Stop the server with **Ctrl+C**. Run this in the project directory.

~~~bash
npm test && npm run build &&
preview=$(mktemp -d) &&
cp public/index.html public/style.css public/app.js "$preview/" &&
ls -1 "$preview" &&
python3 -m http.server 4426 --bind 127.0.0.1 --directory "$preview"
~~~

Open [127.0.0.1:4426](http://127.0.0.1:4426/) and use the browser’s responsive mode at 390 × 844. Repeat **5 → computer → 3 → computer → 2 → computer**. Check that you can read the marks, score and move order. On shorter screens scroll to reach the controls.

![The phone layout stacks the board above the score. O wins with 1, 4 and 7.](images/phone.png)

A fresh copy of those three files just ran the whole game. Everything from `node_modules` that the browser needs is already in `app.js`. Stop the preview with **Ctrl+C**. If you’re rehearsing locally, go straight to section 06.

### 05.2 / Put it on a server

For a public URL, use a **new hostname** you control, pointed at a Linux VM with SSH access, sudo, Nginx, Certbot and its Nginx plugin already set up. Allow HTTP and HTTPS to reach that VM. If you already have a static host, upload the same three files together to its document root and skip to the next check.

On your **computer**, replace the two example values below. Use a host without an existing match-point directory or site configuration. Keep credentials private.

~~~bash
remote='your-user@your-server'
site='match-point.example.com'
ssh "$remote" "mkdir match-point-upload" &&
scp public/index.html public/style.css public/app.js "$remote:match-point-upload/" &&
ssh -t "$remote" "sudo mkdir /var/www/$site && sudo install -m 644 match-point-upload/* /var/www/$site/"
~~~

If either directory exists, stop and inspect it. The commands assume a fresh destination. Now connect to the VM.

~~~bash
ssh "$remote"
~~~

On the **VM**, enter the same real hostname again. These commands assume the Debian or Ubuntu Nginx layout with `sites-enabled` included. This block listens for IPv4 traffic. If your hostname also has an AAAA record pointing here, add `listen [::]:80;` directly below `listen 80;` on an IPv6-enabled host. The backslashes preserve the Nginx variables when Bash writes the file.

~~~bash
site='match-point.example.com'
if sudo test ! -e "/etc/nginx/sites-available/$site" &&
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
then
  echo "Created the configuration for $site."
else
  echo "STOP. Check the hostname, existing configuration and permissions."
fi
~~~

Continue only if you see “Created the configuration” for your hostname. If either file already exists, stop and use another hostname. Read the file you just created and look for your hostname and the literal `$uri`.

~~~bash
sudo cat "/etc/nginx/sites-available/$site"
~~~

Check the output before proceeding. Then run this separate block.

~~~bash
sudo ln -s "/etc/nginx/sites-available/$site" "/etc/nginx/sites-enabled/$site" &&
sudo nginx -t && sudo systemctl reload nginx
~~~

Wait for a successful configuration test and reload. Verify that the HTTP page shows **Match Point** before requesting HTTPS. Complete the Certbot prompts privately.

~~~bash
page=$(curl -fsS "http://$site/") &&
grep -F '<title>Match Point · Code Come Up</title>' <<<"$page" &&
sudo certbot --nginx -d "$site"
~~~

### 05.3 / Check the URL a viewer will use

From any Bash terminal with curl, set `site` to the actual hostname serving your files. This works for the VM and for a static host serving from the site root. If you used a subfolder, include it after the hostname. Leave off the trailing slash.

~~~bash
site='match-point.example.com'
curl -fsSI "https://$site/"
curl -fsSI "https://$site/style.css"
curl -fsSI "https://$site/app.js"
~~~

Look for successful responses and the correct content types for HTML, CSS and JavaScript. Open your HTTPS address on a phone. Tap the center and ask the computer to move. Check for O in 1. Switch to **Two players** and play **1, 4, 2, 5, 3**. X wins across the top. A friend opening the link elsewhere gets a separate game.

If the page is blank, open the browser’s Network panel and inspect `app.js`. Some hosts send HTML for a missing file with a 200 status. Verify that all three filenames match, including capitalization.

## 06 / Get out of the corner

### 06.1 / Change one opening

Look back at 04.5. X owns opposite corners, O owns the center and O has to move. Can you send O to an edge before X builds a fork? Start with the two pairs of opposite corners and pick the top edge each time. Keep the ordinary win and block checks.

Append to **test.mamba**.

~~~mamba
forEvery corners in [[1,5,9], [9,5,1], [3,5,7], [7,5,3]]
  assert.equal choose(corners), 2
present 'O steps to an edge.'
~~~

Run `npm test`. The first position should produce **3 !== 2**. Try your own fix before reading on.

### 06.2 / Replay the trap

In **src/game.mamba**, inside `choose`, insert these two lines directly after `cells = board.cells` and before `order =`.

~~~mamba
  opposite = (cells[1] is 'X' and cells[9] is 'X') or (cells[3] is 'X' and cells[7] is 'X')
  return 2 if moves.length is 3 and cells[5] is 'O' and opposite
~~~

The check is narrow. Exactly three moves have been made. O holds the center, so O can’t finish a line yet. X’s two corners run through that occupied center. There’s no immediate threat to block and the top edge must be empty.

~~~bash
npm test && npm run build && npm start
~~~

Refresh [port 4425](http://127.0.0.1:4425/). Check all five messages in the terminal. Play **1 → computer → 9 → computer**. The strip should show **X1 O5 X9 O2**. O now threatens 8. Try **8 → computer → 3 → computer → 4**. You should see a draw. This answers one specific trap. What other openings would you want to test before calling a player unbeatable?

**Restore the original version.** Stop the server. Remove the two extra strategy lines and the three lines of the corner test. Save, then run `npm test && npm run build && npm start`. Look for the original four passing messages. Refresh and play **1 → computer → 9 → computer**. Expect **O3** again. Stop with **Ctrl+C**.

For another pass, use the [MambaScript reference](https://mambascript.org/docs/reference/) to trace the short-circuiting `or` expression. Read [Kofu components](https://kofu.codecomeup.com/docs/components/) and [events](https://kofu.codecomeup.com/docs/events/) with `tile` open. Follow one click from its square number to the point on the scoreboard.
