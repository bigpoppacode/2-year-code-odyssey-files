# Nine Squares

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 26 · Grid constraints with MambaScript and Kofu**

## Can a number fit the row and still be wrong?

Cover the board below the top row. Can a 6 go in the third square? Uncover just column three and check again. Now look one row down and two places to the left. That clue changes the answer.

![Enter a number that breaks a box rule without duplicating its row or column.](images/proof.png)

Load a puzzle, lock the starting clues and highlight conflicts. Finish the grid and check every row, column and box.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-sudoku
cd my-sudoku
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4626/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-sudoku` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

Count from zero in code. Position 2 lies in row 0, column 2 and box 0. Position 9 lies in row 1, column 0 and the same box. Two sixes in these positions break exactly one rule. To number boxes, count bands of three rows, multiply by three, then add the column group.

## 3 / Write the rules

Replace **`src/rules.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Enter one row per line so the answer key is easy to read. Joining before splitting preserves the leading zeroes.

```mamba
puzzle = [
  '530070000'
  '600195000'
  '098000060'
  '800060003'
  '400803001'
  '700020006'
  '060000280'
  '000419005'
  '000080079'
].join('').split('').map Number

solution = [
  '534678912'
  '672195348'
  '198342567'
  '859761423'
  '426853791'
  '713924856'
  '961537284'
  '287419635'
  '345286179'
].join('').split('').map Number

row = (i) -> Math.floor(i / 9)
col = (i) -> i % 9
box = (i) -> 3 * Math.floor(row(i) / 3) + Math.floor(col(i) / 3)
```

Ignore blanks. A filled square conflicts when a different square has the same value and shares any one of its three groups. Returning a boolean for every square lets us highlight both ends of a mistake.

```mamba
conflicts = (grid) ->
  grid.map (digit, i) ->
    return no unless digit
    grid.some (other, j) ->
      return no if i is j or digit isnt other
      row(i) is row(j) or col(i) is col(j) or box(i) is box(j)

solved = (grid) ->
  grid.length is 81 and grid.every((n) -> Number.isInteger(n) and n >= 1 and n <= 9) and not conflicts(grid).some(Boolean)
```

Allow zero only for erasing. Check the original puzzle on every edit. The hint targets an editable mismatch, then uses the same write path.

```mamba
enter = (grid, i, digit) ->
  return grid unless puzzle[i] is 0
  return grid unless Number.isInteger(digit) and digit >= 0 and digit <= 9
  copy = grid.slice()
  copy[i] = digit
  copy

hint = (grid, i) ->
  if puzzle[i] or grid[i] is solution[i]
    i = grid.findIndex (digit, j) -> digit isnt solution[j]
  enter grid, i, solution[i]

share {puzzle, solution, row, col, box, conflicts, solved, enter, hint}
```

## 4 / Catch a bug

A nearly finished grid with one blank can have zero conflicts. Calling that a win would let a player celebrate before entering the last digit. Require 81 filled squares and check all three kinds of neighbors. Tests also try to erase a printed clue through the rules directly.

Replace **`test.mamba`** with this listing.

Prove that the example cannot be caught by checking just the row and column.

```mamba
grab assert from 'node:assert/strict'
grab {puzzle, solution, row, col, box, conflicts, solved, enter, hint} from './src/rules.mamba'

assert.notEqual row(2), row(9)
assert.notEqual col(2), col(9)
assert.equal box(2), box(9)
wrong = enter puzzle, 2, 6
flags = conflicts wrong
assert.equal flags[2], yes
assert.equal flags[9], yes
assert.equal flags.filter(Boolean).length, 2
assert.equal conflicts(enter(puzzle, 2, 7))[2], yes
assert.equal conflicts(enter(puzzle, 2, 8))[2], yes
assert.equal enter(wrong, 9, 0), wrong
assert.equal hint(wrong, 2)[2], 4
assert.equal hint(wrong, 9)[9], 6
assert.equal solved(enter(solution, 2, 0)), no
assert.equal solved(enter(solution, 2, 5)), no
assert.equal solved(solution), yes
assert.equal puzzle[2], 0
present 'Rows, columns, boxes, clues and completion passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Start on the square we’ll demonstrate. Give each button coordinates starting at one for players. Include the conflict in its accessible name.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, p, span, button, aside} from '@codecomeup/kofu/view'
grab {puzzle, row, col, conflicts, solved, enter, hint} from './rules.js'

blueprint Nine inheritsFrom Komponent
  state: -> {grid: puzzle, selected: 2}

  square: (digit, i, bad) ->
    name = if puzzle[i] then 'clue' otherwise 'entry'
    name += ' chosen' if i is @state.selected
    name += ' bad' if bad
    label = "Row #{row(i) + 1} column #{col(i) + 1} • #{digit or 'empty'}"
    label += ' conflict' if bad
    attrs =
      className: name
      'aria-label': label
      disabled: Boolean puzzle[i]
      onclick: => @setState {selected: i}
    button attrs, String(digit or '')
```

Calculate the warnings once per render. Give the player a count of remaining blanks even when there is no conflict.

```mamba
  present: ->
    grid = @state.grid
    index = @state.selected
    bad = conflicts grid
    left = grid.filter((n) -> n is 0).length
    note = "#{left} blanks"
    note = 'Conflict • check pink cells' if bad.some Boolean
    note = 'Solved' if solved grid
    write = (n) => @setState {grid: enter(grid, index, n)}
    main =>
      header =>
        span 'Code Come Up  /  26'
        span 'Sudoku'
      div '.row', =>
        h1 'Nine Squares'
        button {onclick: => @setState {grid: puzzle, selected: 2}}, 'Reset'
      div '.game', =>
        div '.grid', =>
          grid.forEach (digit, i) => @square digit, i, bad[i]
        aside =>
          div '.keys', =>
            [1,2,3,4,5,6,7,8,9].forEach (n) =>
              button {onclick: => write n}, String n
          div '.actions', =>
            button {onclick: => write 0}, 'Erase'
            button '.primary', {onclick: => @setState {grid: hint(grid, index)}}, 'Hint'
          p '.status', {role: 'status'}, note
          p '.hint', 'Select a square and enter a digit. Gray clues stay locked. Use 1–9 once in every row, column and box.'

mount Nine, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4626/). **Enter a number that breaks a box rule without duplicating its row or column.**

1. Select row one, column three, then press **6**. Both sixes turn pink. Check the coordinates against the top row and third column. The conflicting printed 6 remains locked.
2. Press **Erase**, then **4**. Look for a clear board. Select an empty square and use **Hint** to fill it from the answer key.
3. Finish by following the nine rows of `solution` from the rules or use Hint repeatedly. The final digit produces **Solved**. Press **Reset** for another take.

## 7 / Viewer challenge

**Add a hint that preserves the starting clues.**

Can you fill one square safely if somebody has already made a legal-looking mistake?

**Solution.** Read `solution[i]` for the selected editable square. Route the answer through `enter` so the clue lock applies to hints too. When a selected square is already correct, jump to the first mismatched entry. Try row one, column three with a 1, then press Hint. It becomes 4. This answer key belongs to the supplied puzzle only.

## 8 / Restore and rehearse deployment

Reset restores the puzzle and selects the first blank. To try your own puzzle later, change the puzzle and its answer key together.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4726 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4726/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
