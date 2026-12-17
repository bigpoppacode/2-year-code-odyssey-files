# Afterglow

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 21 · Collision detection with MambaScript and Kofu**

## Did the ball hit the side of the brick or the bottom?

Freeze a ball just to the right of a brick. It is drifting left and down. If we reverse its vertical speed, it will climb straight into the brick. Which arrow has to change sign?

![Bounce off a side, lose a life and break the final brick.](images/proof.png)

Move the paddle, bounce the ball and clear a wall of bricks. Lose a life when you miss and win when the last brick breaks.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-brick-breaker
cd my-brick-breaker
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4621/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-brick-breaker` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

The court is 360 units wide and 300 tall. Use a square ball with a five-unit half-width. In practice the near brick ends at x = 100. A ball centered at 106 has its left edge at 101. After one step left by two, that edge would be 99. It crossed the right face, so horizontal speed changes from −2 to +2. Vertical speed stays positive. Watch the status strip for that decision.

## 3 / Write the rules

Replace **`src/rules.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Keep court units separate from screen pixels. Build a full wall or a small demonstration. A stationary ball follows the paddle before the serve.

```mamba
setup = (drill) ->
  bricks = []
  if drill
    bricks = [{x: 44, y: 72}, {x: 152, y: 32}]
  else
    forEvery row in [0,1,2]
      forEvery col in [0,1,2,3,4]
        bricks.push {x: 24 + 64 * col, y: 32 + 24 * row}
  {drill, bricks, lives: 3, hits: 0, bat: 180, x: 180, y: 265, live: no, note: 'Ready'}

aim = (game, center) ->
  bat = Math.max 36, Math.min(324, center)
  x = if game.live then game.x otherwise bat
  Object.assign {}, game, {bat, x}

serve = (game) ->
  return game if game.live or not game.lives or not game.bricks.length
  ball = {x: game.bat, y: 265, dx: 1, dy: -2}
  if game.drill
    if game.hits is 0
      ball = {x: 106, y: 77, dx: -2, dy: 2}
    else
      ball.dx = 0
  Object.assign {}, game, ball, {live: yes, note: 'In play'}
```

Move one step. An overlap tells us we have contact. The previous edge tells us which axis to reverse. For a corner tie this game gives the side priority.

```mamba
step = (old) ->
  return old unless old.live
  g = Object.assign {}, old
  g.x += g.dx
  g.y += g.dy
  if g.x < 5 or g.x > 355
    g.dx *= -1
    g.x = old.x
  if g.y < 5
    g.dy *= -1
    g.y = old.y

  brick = g.bricks.find (b) ->
    across = g.x + 5 > b.x and g.x - 5 < b.x + 56
    across and g.y + 5 > b.y and g.y - 5 < b.y + 16
  if brick
    if old.x + 5 <= brick.x or old.x - 5 >= brick.x + 56
      g.dx *= -1
      g.x = old.x
      g.note = 'Side hit'
    else
      g.dy *= -1
      g.y = old.y
      g.note = 'Top or bottom hit'
    g.bricks = g.bricks.filter (item) -> item isnt brick
    g.hits += 1
    unless g.bricks.length
      g.live = no
      g.note = 'Wall cleared'
```

Only catch a descending ball crossing the top of the paddle. A miss parks the next ball and pauses the simulation.

```mamba
  if old.y <= 265 and g.y > 265 and Math.abs(g.x - g.bat) <= 41
    g.dy = -2
    g.dx = (g.x - g.bat) / 16
    g.y = 265
    g.note = 'Return'
  if g.y >= 305
    g.live = no
    g.lives -= 1
    g.x = g.bat
    g.y = 265
    g.note = if g.lives then 'Miss • serve again' otherwise 'Game over'
  g

share {setup, aim, serve, step}
```

## 4 / Catch a bug

Reversing vertical speed on every collision looks fine until a side hit. Catch it with the practice launch. Also test a miss at the very bottom and make sure an ended game ignores another tick.

Replace **`test.mamba`** with this listing.

Advance a fixed number of ticks. This finishes even if a bug leaves a ball stranded in play.

```mamba
grab assert from 'node:assert/strict'
grab {setup, aim, serve, step} from './src/rules.mamba'

game = step serve setup yes
assert.equal game.dx, 2
assert.equal game.dy, 2
assert.equal game.hits, 1
run = (g) ->
  i = 0
  while i < 180
    g = step g
    i += 1
  g
game = run game
assert.equal game.lives, 2
assert.equal game.live, no
won = run serve game
assert.equal won.note, 'Wall cleared'
assert.equal step(won), won
assert.equal serve(won), won
assert.equal aim(game, -50).bat, 36
ball = Object.assign {}, serve(setup(no)), {dy: 2, dx: 0}
assert.equal step(ball).dy, -2
assert.equal step(Object.assign({}, ball, {y: 304, lives: 1})).note, 'Game over'
present 'Side, miss, final brick, paddle and last life passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Start one interval per serve. Clear it on a reset or stop. Kofu calls the genesis hook once when this single screen is created.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, p, span, button} from '@codecomeup/kofu/view'
grab {setup, aim, serve, step} from './rules.js'

blueprint Arcade inheritsFrom Komponent
  state: -> {game: setup(no)}

  komponentGenesis: ->
    window.addEventListener 'keydown', (e) =>
      if e.key is 'ArrowLeft' or e.key is 'ArrowRight'
        e.preventDefault()
        delta = if e.key is 'ArrowLeft' then -18 otherwise 18
        @move @state.game.bat + delta

  move: (x) -> @setState {game: aim(@state.game, x)}

  reset: (drill) ->
    clearInterval @clock
    @setState {game: setup(drill)}

  startClock: ->
    clearInterval @clock
    tick = =>
      old = @state.game
      game = step old
      @setState {game}
      clearInterval @clock unless game.live
    @clock = setInterval tick, 16

  launch: ->
    @setState {game: serve(@state.game)}
    @startClock() if @state.game.live
```

Use percentages to draw the rectangles. Convert pointer coordinates back to court units using the rendered width. The ball and paddle positions use centers, while a brick starts at its top left.

Kofu can listen for events at the root of the app. If you measure that whole page, the paddle will fall short of both edges on a wide screen. Start at the actual element under the pointer and follow `closest` up to the court. Even a tap on a brick uses the court’s width.

```mamba
  shape: (name, x, y, w, h) ->
    style = "left:#{x / 3.6}%;top:#{y / 3}%;width:#{w / 3.6}%;height:#{h / 3}%"
    span {className: name, style}

  present: ->
    g = @state.game
    point = (event) =>
      box = event.target.closest('.court').getBoundingClientRect()
      @move (event.clientX - box.left) * 360 / box.width
    main =>
      header =>
        span 'Code Come Up  /  21'
        span "Lives #{g.lives}  /  Hits #{g.hits}"
      div '.row', =>
        h1 'Afterglow'
        p '.status', {role: 'status'}, g.note
      div '.court', {onpointermove: point, onpointerdown: point}, =>
        g.bricks.forEach (b) =>
          color = Math.floor(b.y / 24) % 3
          @shape "brick b#{color}", b.x, b.y, 56, 16
        @shape 'bat', g.bat - 36, 270, 72, 9
        @shape 'ball', g.x - 5, g.y - 5, 10, 10
```

Leave both reset options available at all times. Prevent extra launches while a ball is in motion.

```mamba
      div '.actions', =>
        locked = g.live or not g.lives or not g.bricks.length
        button '.primary', {disabled: locked, onclick: => @launch()}, 'Launch'
        button {onclick: => @reset no}, 'Full wall'
        button {onclick: => @reset yes}, 'Two-brick drill'
      p '.hint', 'Move inside the court or press ← →. Catch the ball near an edge to steer it.'

mount Arcade, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4621/). **Bounce off a side, lose a life and break the final brick.**

1. Click **Two-brick drill**. Leave the paddle centered. Click **Launch**. Watch the ball rebound to the right and the event strip show **Side hit**.
2. Let it fall past the paddle. The counter drops from three lives to two. The center brick stays put. Click **Launch** again. The vertical serve clears it and the status changes to **Wall cleared**.
3. Pick **Full wall**. Before launching, move the pointer from the far left to the far right inside the court. The paddle should touch both walls. Launch and move with the pointer, a touch drag, or repeated left and right arrow presses. Aim with the paddle edges. Move away from the ball three times to test game over.

## 7 / Viewer challenge

**Speed the ball up after every five bricks.**

How can a hit change the pace without allowing the ball to jump through a thin brick?

**Solution.** In `startClock`, replace `@clock = setInterval tick, 16` with `@clock = setInterval tick, Math.max(8, 16 - 2 * Math.floor(@state.game.hits / 5))`. In `tick` after `@setState {game}`, add `@startClock() if game.live and game.hits isnt old.hits and game.hits % 5 is 0` at the same indentation. The old interval is cleared before a new one starts. Rebuild and play Full wall. At five hits each step takes 14 ms and at ten it takes 12 ms. Distances per step stay small.

## 8 / Restore and rehearse deployment

Remove the extra conditional and restore the 16 ms interval. Full wall starts a new game with three lives.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4721 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4721/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
