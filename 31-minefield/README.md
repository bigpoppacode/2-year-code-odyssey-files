# Drift Field

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 31 · Neighbor traversal with MambaScript and Kofu**

## Why did one click clear half the board?

One click opens the shoreline, spills down the left side and stops in a crooked line. Why does the wave die at the numbers? A zero makes a promise about all eight neighbors. A one breaks that promise.

![Reveal one safe region and stop at numbered neighbors.](images/proof.png)

Reveal a square, use the surrounding numbers to place flags and clear the board. One click can open an entire empty region.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-minefield
cd my-minefield
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4631/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-minefield` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

Start at the top left, square 0. Its only neighbors are 1, 7 and 8. If the count at 0 is zero, all three can go on a waiting list. A square with a positive count still opens, but it adds nothing to the list. This is breadth-first search. Each slot in the queue is a square waiting for a visit.

## 3 / Write the rules

Replace **`src/rules.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Use an array of mine positions. A shuffled board samples without replacement so two mines can never share a tile.

```mamba
practice = [4,10,18,24,32,38,46,12,41]
cells = Array.from {length: 49}, (value, i) -> i

begin = (mixed) ->
  mines = practice
  if mixed
    bag = cells.slice()
    mines = []
    while mines.length < 9
      pick = Math.floor(Math.random() * bag.length)
      mines.push bag.splice(pick, 1)[0]
  {mines, open: [], flags: [], result: ''}

near = (i) ->
  cells.filter (j) ->
    across = Math.abs(i % 7 - j % 7)
    down = Math.abs(Math.floor(i / 7) - Math.floor(j / 7))
    j isnt i and across <= 1 and down <= 1

count = (game, i) ->
  near(i).filter((j) -> game.mines.includes j).length
```

A flag is a reversible player guess. Only closed squares can carry one. Freeze the board as soon as the game ends.

```mamba
flag = (game, i) ->
  return game if game.result or game.open.includes(i)
  if game.flags.includes i
    flags = game.flags.filter (j) -> j isnt i
  else
    flags = game.flags.concat [i]
  Object.assign {}, game, {flags}
```

Keep the visited positions in a set. The queue grows as we walk it. A numbered tile ends that branch while other branches keep going.

```mamba
reveal = (game, i) ->
  return game if game.result or game.open.includes(i) or game.flags.includes(i)
  return Object.assign({}, game, {result: 'Mine hit'}) if game.mines.includes i
  seen = make Set game.open
  seen.add i
  queue = [i]
  cursor = 0
  while cursor < queue.length
    tile = queue[cursor]
    cursor += 1
    if count(game, tile) is 0
      forEvery next in near(tile)
        unless seen.has(next) or game.flags.includes(next)
          seen.add next
          queue.push next
  open = Array.from seen
  result = if open.length + game.mines.length is cells.length then 'Field cleared' otherwise ''
  Object.assign {}, game, {open, result}

share {cells, begin, near, count, flag, reveal}
```

## 4 / Catch a bug

In a flat array, square 6 sits beside square 7 in memory. On screen they are on opposite sides of the board. Compute the row and column before looking for neighbors. The next trap is revisiting zeroes forever. Mark a square as seen before adding it to the queue.

Replace **`test.mamba`** with this listing.

Test the exact border after the first click. Then use the known mine layout to check the win and the final lock.

```mamba
grab assert from 'node:assert/strict'
grab {cells, begin, near, count, flag, reveal} from './src/rules.mamba'

assert.deepEqual near(0), [1,7,8]
assert.deepEqual near(6), [5,12,13]
start = begin no
wave = reveal start, 0
assert.equal wave.open.includes(2), yes
assert.equal count(wave, 2), 1
assert.equal wave.open.includes(3), no
guard = flag start, 1
assert.equal reveal(guard, 1), guard
assert.equal reveal(guard, 0).open.includes(1), no
assert.equal reveal(start, 4).result, 'Mine hit'
game = start
forEvery i in cells
  game = reveal game, i unless game.mines.includes i
assert.equal game.result, 'Field cleared'
assert.equal game.open.length, 40
assert.equal reveal(game, 4), game
assert.equal (make Set begin(yes).mines).size, 9
present 'Borders, wave, flags and both endings passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Use a mode button so touch, keyboard and mouse players can all set flags. A new map always returns the player to Reveal.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, p, span, button} from '@codecomeup/kofu/view'
grab {cells, begin, count, flag, reveal} from './rules.js'

blueprint Field inheritsFrom Komponent
  state: -> {game: begin(no), marking: no}

  reset: (mixed) -> @setState {game: begin(mixed), marking: no}

  pick: (i) ->
    action = if @state.marking then flag otherwise reveal
    @setState {game: action(@state.game, i)}

  tile: (g, i) ->
    visible = g.open.includes i
    name = 'fog'
    face = ''
    if visible
      value = count g, i
      name = if value then 'open' otherwise 'zero'
      face = String(value or '')
    else if g.result and g.mines.includes i
      name = 'mine'
      face = '✹'
    else if g.flags.includes i
      name = 'flag'
      face = '⚑'
    label = "Row #{Math.floor(i / 7) + 1} column #{i % 7 + 1} • #{name} #{face}"
    attrs =
      'aria-label': label
      disabled: visible or Boolean(g.result)
      className: name
      onclick: => @pick i
    button attrs, face
```

Display how many safe cells are open. This number only changes when the player uncovers ground. A flag alone proves nothing.

```mamba
  present: ->
    g = @state.game
    main =>
      header =>
        span 'Code Come Up  /  31'
        span "9 mines  /  #{g.flags.length} flags"
      div '.row', =>
        h1 'Drift Field'
        p '.status', {role: 'status'}, g.result or "#{g.open.length} / 40 safe"
      div '.actions', =>
        button {'aria-pressed': not @state.marking, onclick: => @setState {marking: no}}, 'Reveal'
        button {'aria-pressed': @state.marking, onclick: => @setState {marking: yes}}, 'Flag'
        button {onclick: => @reset no}, 'Practice'
        button {onclick: => @reset yes}, 'Shuffle'
      div '.field', =>
        cells.forEach (i) => @tile g, i
      p '.hint', 'Numbers count neighboring mines, including diagonals. Use Flag twice on a tile to unmark it.'

mount Field, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4631/). **Reveal one safe region and stop at numbered neighbors.**

1. Choose **Practice** and reveal the upper-left tile. Point to the boundary. Square 2, in the third column of row one, shows 1. The tile immediately to its right stays closed.
2. Pick **Flag** and mark row two, column four. Return to **Reveal** and click that flag. It stays closed. Reveal row one, column five to see the consequence of a miss.
3. Practice again. To demonstrate a clean finish, avoid the mine indices in `practice`. Read each row from left to right, counting from zero. Open every remaining safe square on the far side. Flags are optional. **Shuffle** scatters nine mines with no first-click guarantee.

## 7 / Viewer challenge

**Prevent a flagged square from opening.**

Does protecting a flag on a direct click also protect it during a wave?

**Solution.** Check `game.flags.includes(i)` before the first reveal and `game.flags.includes(next)` before scheduling a neighbor. Flag the second tile in the top row on a fresh practice board. Reveal the corner to its left. The wave goes around the flag. Remove the flag and open that safe square manually.

## 8 / Restore and rehearse deployment

Practice returns to the original map, clears flags and selects Reveal. The Shuffle layout lasts one game.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4731 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4731/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
