# Night Orchard

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

> **Two ways in.** For the full exercise, follow section 00 from an empty directory. To use the prepared workspace, read 00.1, then run the commands below from this guide’s folder. Use a fresh destination. This replaces the setup in 00.2 and 00.3.
>
> ~~~bash
> cp -R starter night-orchard
> cd night-orchard
> npm ci
> npm test && npm run build && npm start
> ~~~
>
> Visit http://127.0.0.1:4395/ and press **Make a prediction**. Stop with Ctrl+C. Start section 01 from inside `night-orchard`. When a step says to create a file that already exists, replace the starter contents completely. Keep any code the guide tells you to append. The starter test only checks the installation.

**Code Come Up · Build 06 · Build Snake in MambaScript and Kofu**

I’m headed right. If I press Left, I’m asking the snake to turn around and eat its own neck. Easy fix. Ignore Left.

Now I press Up and Left so fast that the snake hasn’t moved yet. Up is legal from Right. Left is legal from Up. So where does the head land?

![The snake has just eaten its first fruit. The next one is two squares above the head.](images/first.png)

Put a finger on the square just left of those eyes. That’s the part of this game that took me two sentences to describe and a whole set of rules to get right.

You’ll make **Night Orchard**, a one-player game you can run at full speed or advance one square at a time. You’ll predict the next move, test the prediction in a terminal and watch the same rule play out on a phone. Then you’ll ship three static files.

## 00 / Before you begin

### 00.1 / Set up the tools

Use Bash on Linux, Node.js 24, npm 11, Python 3 for the deployment rehearsal, an editor and a current browser. This build ran on Node 24.13.0 and npm 11.6.2. The MambaScript and Kofu extensions in VS Code are optional.

~~~bash
node --version
npm --version
python3 --version
~~~

You need internet access to install the packages. The game itself works offline with the local server running. MambaScript handles the rules. Kofu draws the board and connects the controls. There are no accounts or shared scores to store, so we can leave Wardell out of this one.


In the completed game, press **Reset**, then **Step** twice. Press Up and Left without stepping. Predict the next square, then press **Step** once.

### 00.2 / Create the project

Open a terminal in a directory where you want to create a new `night-orchard` folder. Each `&&` waits for the previous command to succeed.

~~~bash
mkdir night-orchard &&
cd night-orchard &&
npm init -y &&
npm install --save-exact mambascript@2.0.4 @codecomeup/kofu@2.0.4 esbuild@0.25.12 &&
mkdir src public &&
printf 'node_modules/\nbuild/\npublic/game.js\n' > .gitignore
~~~

Open **night-orchard** in your editor. Keep this terminal at the project root for all local commands. Keep `package-lock.json` with `package.json` so someone else can run `npm ci`.

### 00.3 / Set up three commands

~~~bash
npm pkg set 'scripts.test=mamba --strict test.mamba' 'scripts.build=mamba --strict -c --esm src/rules.mamba src/game.mamba -o build && esbuild build/game.js --bundle --minify --outfile=public/game.js' 'scripts.start=esbuild --servedir=public --serve=127.0.0.1:4395'
npm pkg get scripts
~~~

Check for `test`, `build` and `start`. Wait until we have written the files to run them. Here’s where each piece goes.

~~~text
night-orchard/
  package.json
  package-lock.json
  test.mamba
  src/
    rules.mamba
    game.mamba
  build/            created by the compiler
  public/
    index.html
    style.css
    game.js         created by the bundler
~~~

Use two spaces for each level of indentation. When a step says **append**, keep the earlier blocks and add the new one underneath. Leave the code fences out of the files.

## 01 / Make a single move

### 01.1 / Give the snake an address

Draw a 13 by 13 grid. Put `[0,0]` in the top left. The first number, x, increases to the right. The second, y, increases as you go down. So the bottom right is `[12,12]`. Point to `[5,7]` and walk two squares right.

Create **src/rules.mamba** with this first block.

~~~mamba
size = 13
moves = {Right: [1,0], Left: [-1,0], Up: [0,-1], Down: [0,1]}
same = (a, b) -> a[0] is b[0] and a[1] is b[1]
points = (game) -> game.body.length - 3

fresh = ->
  body: [[5,7], [4,7], [3,7]]
  fruit: [7,7]
  heading: 'Right'
  queued: ''
  end: ''
~~~

The first pair in `body` is the head. Each pair after it follows the one in front. Read `[[5,7],[4,7],[3,7]]` from the eyes back to the tail. The fruit is waiting at `[7,7]`. What should happen to `[3,7]` on the very first move?

The tail goes away. On the second move we eat, so we keep every old square and add a head. Counting pieces tells us the score. Subtract the three we started with and we never have to remember to increment a separate counter.

### 01.2 / Give each tick one turn

A **tick** is one chance to move. Your fingers can send several instructions between two ticks. A direction change should reserve the next corner. It should never teleport the head.

![Up reserves the next square at 7,6. The head is still at 7,7. A second command cannot turn into the neck at 6,7.](images/turn.svg)

Append to **src/rules.mamba**.

~~~mamba
# Save one corner for the next tick.
turn = (game, key) ->
  return game if game.end or game.queued or not Object.hasOwn(moves, key)
  vertical = moves[key][0] is 0
  return game if vertical is (moves[game.heading][0] is 0)
  Object.assign {}, game, {queued: key}
~~~

`heading` describes the last move. `queued` holds the first legal turn we’ve heard since then. A vertical move has zero horizontal travel. Compare the two axes and you can ignore both “keep going” and “reverse” with one condition. A rejected key leaves the slot open.

If you updated `heading` immediately on each press, Up would change it before the head moved. Left would then seem like a legal corner. Our version waits for a tick to commit Up. Tap Left again **after** that tick to take the next corner.

### 01.3 / Find somewhere to grow

Imagine a snake covering 168 of the 169 cells. Picking random coordinates until you find an empty one could take a while. If all 169 are occupied, when would you stop?

Append to **src/rules.mamba**.

~~~mamba
# Choose from empty cells, even when just one is left.
place = (body, random) ->
  occupied = make Set(body.map((pt) -> pt.join ','))
  free = []
  forEvery y in [0...size]
    forEvery x in [0...size]
      free.push [x,y] unless occupied.has "#{x},#{y}"
  return nothing unless free.length
  free[Math.floor(random() * free.length)]
~~~

We label an occupied square with a string like `7,5`. Two arrays with identical numbers can be different objects. Their labels compare by value, so the set can recognize the same square. The three dots in `[0...size]` leave out 13.

`random` supplies a number from zero up to, but excluding, one. Multiplying by the number of choices and rounding down gives us an index. A test can supply zero to choose the first free square every time. With no free cells, `nothing` signals a win.

### 01.4 / Let the tail leave

![A four-piece snake turns left. Its tail leaves, the other three squares stay occupied and the new head can safely take the fourth square.](images/tail.svg)

Cover the top left square of the first drawing. On an ordinary move, the tail leaves. If you test the new head against all four old squares, you’ll call this a bite. Which three squares should you check?

Append the last block to **src/rules.mamba**.

~~~mamba
# Decide what survives this move before testing for a collision.
tick = (game, random = Math.random) ->
  return game if game.end
  heading = game.queued or game.heading
  [dx, dy] = moves[heading]
  x = game.body[0][0] + dx
  y = game.body[0][1] + dy
  if x < 0 or y < 0 or x >= size or y >= size
    return Object.assign {}, game, {end: 'Wall', queued: ''}
  head = [x,y]
  ate = same head, game.fruit
  kept = if ate then game.body otherwise game.body.slice(0,-1)
  if kept.some((pt) -> same pt, head)
    return Object.assign {}, game, {end: 'Bite', queued: ''}
  body = [head].concat kept
  fruit = game.fruit
  if ate
    target = {4: [7,5], 5: [3,3]}[body.length]
    if target and not body.some((pt) -> same pt, target)
      fruit = target
    otherwise
      fruit = place body, random
  end = if fruit then '' otherwise 'Harvest complete'
  {body, fruit, heading, queued: '', end}

share {fresh, turn, tick, size, points, place}
~~~

Read `kept` as “what will still be here when I arrive?” If we ate, keep everything. Otherwise, `slice(0,-1)` leaves off the last item. Test the head against that list, then put it at the front. On a crash, keep the last safe board so a player can see what went wrong.

The first few fruit have preferred addresses so you can repeat the opening in practice. There’s a catch. Come down into `[7,7]` from above and your body might already cover `[7,5]`. We check the address before using it. Once we’ve eaten three fruit, every new one comes from the free list.

## 02 / Prove it without a screen

### 02.1 / Play the opening in a test

Create **test.mamba** in the project root.

~~~mamba
grab assert from 'node:assert/strict'
grab {fresh, turn, tick, size, points, place} from './src/rules.mamba'

start = fresh()
assert.equal turn(start, 'Left'), start
assert.equal turn(start, 'Right'), start
assert.deepEqual tick(start).body, [[6,7],[5,7],[4,7]]
first = tick tick start
assert.equal points(first), 1
assert.deepEqual first.fruit, [7,5]
up = turn first, 'Up'
assert.equal turn(up, 'Left'), up
assert.equal turn(up, 'Down').queued, 'Up'
corner = tick up
assert.deepEqual corner.body[0], [7,6]
second = tick corner
assert.equal points(second), 2
assert.deepEqual second.fruit, [3,3]
assert.deepEqual start, fresh()
present 'Two fruit, five segments. The turn held.'
~~~

Read `tick tick start` from the inside out. It means `tick(tick(start))`. The first tick gets us to column six and the next eats the fruit at column seven.

`assert.equal` checks that the ignored turn gives us the very same game object back. `assert.deepEqual` checks the values inside the coordinate arrays. The final comparison checks that moving forward left our starting position intact.

~~~bash
npm test
~~~

Expect **Two fruit, five segments. The turn held.** You just played four moves before writing any HTML.

### 02.2 / Make the wrong key win

In `turn`, temporarily delete just `game.queued or ` from the first return condition. Leave the rest of the line alone. Save and run `npm test` again.

The first bad result should be **Down** where the test expected **Up**. Both directions are legal when you’re going right. The second press just stole the first one’s turn. Why didn’t the earlier Left test catch it? Left is on the same axis as the original heading, so the axis check still rejected it.

Restore the line to `return game if game.end or game.queued or not Object.hasOwn(moves, key)`. Run `npm test` and wait for the passing line before continuing.

### 02.3 / Test the last square

Append to **test.mamba**.

~~~mamba
# Check both losses and the legal trip through a departing tail.
wall = second
forEvery i in [0...6]
  wall = tick wall
assert.equal wall.end, 'Wall'
assert.deepEqual wall.body[0], [7,0]
assert.equal tick(wall), wall
assert.equal turn(wall, 'Right'), wall
bend = second
forEvery key in ['Left','Down','Right']
  bend = tick turn(bend, key)
assert.equal bend.end, 'Bite'
tail = Object.assign {}, start, {heading: 'Up', body: [[1,1],[1,2],[0,2],[0,1]]}
assert.deepEqual tick(turn(tail, 'Left')).body[0], [0,1]
present 'Wall, bite and moving tail passed.'

# Build a winding path that leaves one last fruit in the top left.
path = []
forEvery y in [0...size]
  row = [0...size]
  row.reverse() if y % 2
  forEvery x in row
    path.push [x,y]
almost = Object.assign {}, start, {heading: 'Left', body: path.slice(1), fruit: [0,0]}
assert.deepEqual place(almost.body, (-> 0.99)), [0,0]
assert.equal tick(almost).end, 'Harvest complete'
assert.equal points(tick(almost)), 166
assert.deepEqual place([[0,0]], (-> 0)), [1,0]
present 'Last free cell and full board passed.'
approach = Object.assign {}, start, {heading: 'Down', body: [[7,6],[7,5],[7,4]]}
assert.deepEqual tick(approach, (-> 0)).fruit, [0,0]
present 'The opening fruit cannot land on a segment.'
~~~

The winding path runs across row zero, back across row one, then across row two. Remove the top left square and the head starts at `[1,0]`, one bite from winning. That lets us test an entire board without playing a perfect game.

~~~bash
npm test
~~~

Look for these four lines.

~~~text
Two fruit, five segments. The turn held.
Wall, bite and moving tail passed.
Last free cell and full board passed.
The opening fruit cannot land on a segment.
~~~

**Pause for a prediction.** How many points can you earn? The grid has 169 cells, but you got three pieces for free. The final score is 166.

## 03 / Put the game on screen

### 03.1 / Give Kofu a home

Create **public/index.html**.

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Night Orchard · Code Come Up</title>
  <link rel="icon" href="data:,">
  <link rel="stylesheet" href="./style.css">
  <script src="./game.js" defer></script>
</head>
<body>
  <div id="app"></div>
</body>
</html>
~~~

The `defer` attribute lets the page finish parsing before the script runs. By the time Kofu looks for `#app`, the element exists.

### 03.2 / Keep the clock out of the rules

Create **src/game.mamba**. This is the first of three blocks.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, div, h1, p, span, button} from '@codecomeup/kofu/view'
grab {fresh, turn, tick, size, points} from './rules.js'

storageKey = 'orchard-best-v1'
readBest = ->
  attempt
    value = Number localStorage.getItem storageKey
    return value if Number.isInteger(value) and value >= 0 and value <= (size*size - 3)
  onFail error
    return 0
  0

arrows = {Up: '↑', Left: '←', Down: '↓', Right: '→'}

blueprint Orchard inheritsFrom Komponent
  state: -> {game: fresh(), mode: 'Ready', best: readBest()}

  steer: (key) ->
    game = turn @state.game, key
    @setState {game} unless game is @state.game

  advance: ->
    game = tick @state.game
    best = Math.max @state.best, points(game)
    if best > @state.best
      attempt
        localStorage.setItem storageKey, String(best)
      onFail error
        console.info 'Best score stays in this tab.'
    mode = if @state.mode is 'Running' then 'Running' otherwise 'Paused'
    mode = 'Finished' if game.end
    @setState {game, mode, best}

  toggle: ->
    return if @state.game.end
    mode = if @state.mode is 'Running' then 'Paused' otherwise 'Running'
    @setState {mode}
~~~

The game knows where the fruit is. The component knows whether the clock should move us. That separation lets **Step** and the running clock call the same `advance` method. Either way, a crash sets the mode to Finished.

`@` refers to this component. Kofu calls `state` to get its initial values. After that, `@state` holds the current values and `@setState` merges in the fields we supply. Reset will replace the game and mode, leaving the best score alone.

Best belongs to this browser’s storage for this origin. A different port, a private window or your public hostname can have a different best. Storage can also be unavailable. The game still keeps the score while the page is open.

**Why the import ends in .js.** The terminal test reads `./src/rules.mamba` directly. The browser build compiles both source files first. In `build/game.js` the neighbor really is `./rules.js`. Let the build create it.

### 03.3 / Own the timer and the keys

Append to **src/game.mamba**. Keep the two spaces before the method names. We’re still inside `Orchard`.

~~~mamba
  # Listen while the game is on screen.
  komponentDidMount: ->
    @keys = (event) =>
      return if event.altKey or event.ctrlKey or event.metaKey
      return unless event.key in ['ArrowUp','ArrowLeft','ArrowDown','ArrowRight']
      event.preventDefault()
      @steer event.key.slice(5) unless event.repeat
    @pause = =>
      @setState {mode: 'Paused'} if @state.mode is 'Running'
    window.addEventListener 'keydown', @keys
    window.addEventListener 'blur', @pause
    @clock = setInterval (=>
      @advance() if @state.mode is 'Running'
    ), 250

  komponentWillUnmount: ->
    clearInterval @clock
    window.removeEventListener 'keydown', @keys
    window.removeEventListener 'blur', @pause
~~~

When Kofu mounts the component, it attaches the keyboard and focus listeners and starts one interval. Every 250 milliseconds the clock checks whether the game is running. This is a target of four moves a second. The clock keeps ticking while paused, so a move can happen immediately after Resume.

`=>` keeps the component available as `@` inside callbacks. We save the handlers so we can remove the same functions when Kofu takes the component off the page. If you created an interval every time you drew the board, what would happen to the speed?

### 03.4 / Translate addresses into tiles

Append the last block to **src/game.mamba**. The final `mount` starts at the left margin.

~~~mamba
  # Draw the last safe board.
  board: (game) ->
    tiles = Array(size * size).fill 'empty'
    index = (pt) -> pt[1] * size + pt[0]
    tiles[index(game.fruit)] = 'fruit' if game.fruit
    forEvery pt in game.body
      tiles[index(pt)] = 'segment'
    tiles[index(game.body[0])] = "head #{game.heading}"
    div '.board', =>
      forEvery tile in tiles
        span {className: tile}, ''

  present: ->
    game = @state.game
    mode = @state.mode
    best = @state.best
    playing = mode is 'Running'
    action = if playing then "Pause" otherwise if mode is "Ready" then "Start" otherwise "Resume"
    action = "Done" if game.end
    status = game.end or mode
    nextKey = game.queued or game.heading
    main =>
      p '.brand', 'CODE COME UP   /   ARCADE   06'
      h1 'Night Orchard'
      div '.stats', =>
        span "Fruit   #{points(game)}"
        span "Length   #{game.body.length}"
        span "Best   #{best}"
      @board game
      div '.info', =>
        span {role: 'status'}, status
        if game.end
          span "Final length  #{game.body.length}"
        otherwise
          span "Next  #{arrows[nextKey]}  #{nextKey}"
      div '.buttons', =>
        button {disabled: Boolean(game.end), onclick: => @toggle()}, action
        button {disabled: playing or Boolean(game.end), onclick: => @advance()}, 'Step'
        button {onclick: => @setState {game: fresh(), mode: 'Ready'}}, 'Reset'
      div '.pad', =>
        forEvery key in Object.keys(arrows)
          @padKey key
      p '.hint', 'Use arrow keys or tap. Step moves one square.'

  padKey: (key) ->
    button {'aria-label': key, onclick: => @steer key}, arrows[key]

mount Orchard, document.querySelector('#app')
~~~

Picture thirteen seats in each row. To reach `[5,7]`, walk past seven rows of thirteen, then five more seats. That’s index 96. Paint the body first and give the head eyes last. The eyes show the direction already traveled. **Next** previews a turn before the head moves.

Look at `padKey`. Each call gets its own direction. The button keeps that value until somebody taps it. Both the key listener and the buttons call `steer`, so a phone gets exactly the same turn rule.

### 03.5 / Light up the orchard

Create **public/style.css**. The two `repeat(13, 1fr)` declarations match `size` in the rules. Each piece uses one grid cell. The eyes and leaf are CSS shapes, so the game needs no image downloads.

~~~css
* { box-sizing: border-box }
body {
  margin: 0;
  min-height: 100svh;
  display: grid;
  place-items: center;
  background: radial-gradient(ellipse at 50% 42%, #362255, #100d1a 72%);
  color: #fff4d8;
  font: 16px system-ui, sans-serif;
}
main { width: min(90vw, 52svh, 465px); min-width: min(90vw, 310px); text-align: center }
.brand { color: #c5adff; font: bold 12px monospace; letter-spacing: .2em; margin: 22px 0 6px }
h1 { margin: 0; font: italic bold clamp(36px, 6svh, 56px) Georgia, serif; letter-spacing: -.04em }
.stats, .info {
  display: flex;
  justify-content: space-between;
  margin: 16px 0;
  color: #ffce66;
  font: bold 15px monospace;
  white-space: pre;
}
.stats span:last-child { color: #86ffe4 }
.stats span:nth-child(2), .info span:last-child { color: #e3d9fb }
.board {
  display: grid;
  grid-template-columns: repeat(13, 1fr);
  grid-template-rows: repeat(13, 1fr);
  aspect-ratio: 1;
  background: #120e21;
  border: 2px solid #8465ac;
  border-radius: 18px;
  box-shadow: 0 0 0 5px #2a1f40, 0 12px 44px #08041877;
  padding: 5px;
}
.board span { position: relative; margin: 1px; border-radius: 29% }
.empty { background: radial-gradient(circle, #4c3c65 1.2px, transparent 1.6px) }
.segment { background: linear-gradient(140deg, #93ffcd, #15bbac); box-shadow: inset 0 -3px #127981 }
.board .head { background: #cdff9a; box-shadow: 0 0 15px #80ffc759; border-radius: 35% 52% 52% 35% }
.head::before, .head::after, .fruit::after {
  content: "";
  position: absolute;
  background: #171227;
  border-radius: 50%;
  width: 18%;
  height: 18%;
  top: 20%;
  right: 23%;
}
.head::after { top: 63% }
.Up { transform: rotate(-90deg) }
.Down { transform: rotate(90deg) }
.Left { transform: rotate(180deg) }
.board .fruit {
  margin: 15% 13% 11%;
  border-radius: 50%;
  background: radial-gradient(circle at 34% 28%, white 6%, #ffe875 12%, #ff9432 72%);
  box-shadow: 0 0 18px #ffa332b0;
}
.fruit::after { background: #a6f569; width: 42%; height: 25%; top: -17%; transform: rotate(-38deg); right: 4% }
.buttons, .pad { display: flex; gap: 8px }
button {
  flex: 1;
  border: 1px solid #675485;
  border-radius: 12px;
  background: #302449;
  color: inherit;
  cursor: pointer;
  font: 700 16px system-ui;
  min-height: 44px;
  touch-action: manipulation;
}
.buttons button:first-child { background: #ffce66; border-color: #ffce66; color: #211633 }
button:disabled { opacity: .5; cursor: default }
button:enabled:hover { filter: brightness(1.2) }
button:focus-visible { outline: 3px solid #86ffe4; outline-offset: 2px }
.pad { margin-top: 12px; display: grid; grid-template-columns: repeat(3, 1fr); width: min(60%,220px); margin-inline: auto }
.pad button { font-size: 22px; color: #a7fce3 }
.pad button:first-child { grid-column: 2 }
.pad button:nth-child(2) { grid-column: 1 }
.hint { font-size: 13px; color: #cbbcdc; margin: 14px 0 20px }
@media (max-height: 820px) {
  main { width: min(90vw, 47svh); min-width: min(90vw, 285px) }
  .brand, .stats, .info, .hint { margin: 10px 0 }
  .pad { margin-top: 8px; gap: 5px }
}
@media (max-height: 640px) {
  main { min-width: min(90vw, 252px) }
  .brand { display: none }
  h1 { font-size: 30px }
  .stats, .info { font-size: 13px }
  .hint { margin: 5px 0; font-size: 11px }
}
~~~

### 03.6 / Build and start

From the root of **night-orchard**, run the following.

~~~bash
npm test && npm run build && npm start
~~~

Look for both compiled filenames, a bundled `public/game.js` and the local address. Open [127.0.0.1:4395](http://127.0.0.1:4395/). Leave that terminal open. After editing MambaScript, run `npm run build` from a second terminal in the project root and refresh the page.

![The starting position with three mint squares, a fruit two squares to the right and controls below the board.](images/start.png)

The game waits in **Ready**. A previous best can be higher than zero. If the page is blank, check that `public/game.js` exists, then open your browser console. If only the colors are missing, check the spelling and location of `public/style.css`.

## 04 / Try the proof

### 04.1 / Eat twice and freeze the corner

Start at **Reset**. Click inside the game before using the arrows. Don’t press Start during this exercise. Read each row, predict the next address and then try it.

| Input | Head after the move | What to watch |
| --- | --- | --- |
| Left, then Step | `[6,7]` | The reversal is ignored. Length stays 3. |
| Step | `[7,7]` | Fruit 1, length 4. Look above the head. |
| Up, then Left with no Step between | `[7,7]` | Next still says Up. |
| Step | `[7,6]` | The eyes turn up. |
| Step | `[7,5]` | Fruit 2, length 5. |

![After the second fruit the five pieces form a corner. The new fruit is above and to the left.](images/corner.png)


### 04.2 / Count the distance to the wall

Keep going up. How many times can you safely press **Step** from row five? Count down through four, three, two, one, zero. Press it once more.

![Wall ends the run on the last safe square. The final length is five and the score is two.](images/wall.png)

The sixth press would put the head at `[7,-1]`. Stop on the last safe square. Show the final length, then reload. The board resets and a best of at least two should remain if storage is available.

### 04.3 / Bite your own body

Narrow the browser to a phone width. Tap **Reset**, then **Step**, **Step**, **Up**, **Step**, **Step**. Back at the corner? Now take one step in each direction below.

1. **Left**, **Step** takes the head to `[6,5]`.
2. **Down**, **Step** takes it to `[6,6]`.
3. **Right**, **Step** tries to enter `[7,6]`. That square still belongs to the body.

![The narrow screen shows Bite, final length five and the directional pad.](images/bite.png)

Point to the tail at `[7,7]`. That’s the piece that would leave. It’s one row too far down to save you.

### 04.4 / Protect a player who changes tabs

Press **Reset**, then **Start**. Immediately switch to another browser tab and wait three seconds. Come back. Expect **Paused**. One tick might slip in before the window loses focus. The board should hold still while you’re away. Click **Resume** and watch movement restart. Try **Pause** manually too.

**Your turn.** Give the player a slower practice speed. Change the interval from `250` to `500` in `src/game.mamba`. Before you rebuild, predict which tests should change.

~~~bash
npm test && npm run build
~~~

Refresh. Play straight ahead. Measure between moves because the clock is already ticking when you press Start. At half speed the two moves to the first fruit still take two ticks. All four lines should still pass because the tests count moves. Restore `250` and save before shipping.

## 05 / Ship Night Orchard

### 05.1 / Rehearse from a clean directory

Stop the local server with **Ctrl+C**. Save all files. From the project root, run this block in Bash. It copies only the three files your browser needs to a new, temporary folder and starts a second server there.

~~~bash
npm test && npm run build &&
preview=$(mktemp -d) &&
cp public/index.html public/style.css public/game.js "$preview/" &&
ls -1 "$preview" &&
python3 -m http.server 4396 --bind 127.0.0.1 --directory "$preview"
~~~

Visit [127.0.0.1:4396](http://127.0.0.1:4396/) and replay the two-fruit corner. Refresh to check the best score, then press **Start** and let the snake hit the wall. Stop the server with **Ctrl+C**.

### 05.2 / Put it on a server

For a public URL, use a **new hostname** you control, pointed at a Linux VM with SSH access, sudo, Nginx, Certbot and its Nginx plugin already set up. Allow HTTP and HTTPS to reach that VM. If you already have a static host, upload the same three files together to its document root and skip to the next check.

On your **computer**, replace the two example values below. Use a host without an existing snake directory or site configuration. Keep credentials private.

~~~bash
remote='your-user@your-server'
site='snake.example.com'
ssh "$remote" "mkdir snake-upload" &&
scp public/index.html public/style.css public/game.js "$remote:snake-upload/" &&
ssh -t "$remote" "sudo mkdir /var/www/$site && sudo install -m 644 snake-upload/* /var/www/$site/"
~~~

If either directory exists, stop and inspect it. The commands assume a fresh destination. Now connect to the VM.

~~~bash
ssh "$remote"
~~~

On the **VM**, enter the same real hostname again. These commands assume the Debian or Ubuntu Nginx layout with `sites-enabled` included. This block listens for IPv4 traffic. If your hostname also has an AAAA record pointing here, add `listen [::]:80;` directly below `listen 80;` on an IPv6-enabled host. The backslashes preserve the Nginx variables when Bash writes the file.

~~~bash
site='snake.example.com'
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

Wait for a successful configuration test and reload. Verify that the HTTP page shows **Night Orchard** before requesting HTTPS. Complete the Certbot prompts privately.

~~~bash
page=$(curl -fsS "http://$site/") &&
grep -F '<title>Night Orchard · Code Come Up</title>' <<<"$page" &&
sudo certbot --nginx -d "$site"
~~~

### 05.3 / Check the URL a viewer will use

From any Bash terminal with curl, set `site` to the actual hostname serving your files. This works for the VM and for a static host serving from the site root. If you used a subfolder, include it after the hostname. Leave off the trailing slash.

~~~bash
site='snake.example.com'
curl -fsSI "https://$site/"
curl -fsSI "https://$site/style.css"
curl -fsSI "https://$site/game.js"
~~~

Expect successful responses for all three files. Open the HTTPS address on a second device. Tap Step twice and look for the fruit above the head. Take the corner. Check that Reset gives you the three-piece snake and keeps your best on that device.

If the page loads but won’t play, inspect the response for `game.js`. Some hosts return the home page for every missing file. A 200 with HTML where the browser expected JavaScript can still leave the board blank.

## 06 / Leave them with a challenge

**What would it take to play on a smaller board?** Try eleven squares per side. Change `size` and both CSS repeats. Before you touch the tests, predict which check will fail. The first two fruit still fit and the top wall is still row zero. A full board now awards 118 points. Change the final score assertion, run the tests and rebuild. Restore the original size, styles and expected score together to return to the original version.

After restoring all three files, run `npm test && npm run build` from the project root. If the local server is stopped, run `npm start`. Refresh [the original game](http://127.0.0.1:4395/) and repeat the two-fruit opening. Skipping the rebuild pairs eleven columns of game logic with thirteen columns of CSS.

Want to take this further? Start with the [MambaScript reference](https://mambascript.org/docs/reference/) for functions and arrays and the [Kofu field guide](https://kofu.codecomeup.com/) for components and events. Trace one tap all the way from `padKey` to the square that gets the eyes.
