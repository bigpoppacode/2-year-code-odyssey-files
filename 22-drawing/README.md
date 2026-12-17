# Brush Club

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 22 · Pointer input with MambaScript and Kofu**

## Can I undo a whole brushstroke in one click?

Sign your name in the air. Did you think about every point your finger passed through, or about the sweep of each stroke? The Undo button should speak the same language as your hand.

![Draw two strokes, undo the last one and open the exported PNG.](images/proof.png)

Draw with a mouse or finger. Change the brush, undo a stroke and save the finished picture as a PNG.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-drawing
cd my-drawing
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4622/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-drawing` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

A blue line from one corner to the other might generate eighty pointer events. Store one object with a color, a width and eighty points. A single tap stores one point. When someone presses Undo, remove the last object and repaint the remaining strokes on clean paper.

## 3 / Write the rules

Replace **`src/rules.mamba`** with this listing.

Scale both axes independently. Keep completed strokes in order and leave one slot for a redo.

```mamba
point = (box, x, y) ->
  {x: (x - box.left) * 960 / box.width, y: (y - box.top) * 540 / box.height}

blank = -> {strokes: [], spare: null}

add = (book, stroke) ->
  {strokes: book.strokes.concat([stroke]), spare: null}

undo = (book) ->
  return book unless book.strokes.length
  strokes = book.strokes.slice()
  spare = strokes.pop()
  {strokes, spare}

redo = (book) ->
  return book unless book.spare
  add book, book.spare

share {point, blank, add, undo, redo}
```

## 4 / Catch a bug

The canvas has two sizes. A phone might display 320 pixels of width while our file holds 960. Drawing with screen coordinates would squeeze the picture into one corner. Test the middle of a scaled canvas and insist it lands at the middle of the export.

Replace **`test.mamba`** with this listing.

Represent the first stroke with a pair of points and the second with one tap. Undo should restore the whole first stroke.

```mamba
grab assert from 'node:assert/strict'
grab {point, blank, add, undo, redo} from './src/rules.mamba'

box = {left: 10, top: 20, width: 320, height: 180}
middle = point box, 170, 110
assert.deepEqual middle, {x: 480, y: 270}
wave = {points: [middle, point(box, 330, 200)]}
dot = {points: [middle]}
two = add add(blank(), wave), dot
one = undo two
assert.deepEqual one.strokes, [wave]
assert.deepEqual redo(one), two
assert.equal redo(two), two
assert.equal add(one, wave).spare, null
assert.deepEqual undo(blank()), blank()
present 'Scaling, one-stroke undo and redo passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Paint from stored geometry. A one-point stroke needs its own circle since there’s no second point to draw a segment to.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, p, span, button, label, input} from '@codecomeup/kofu/view'
grab {point, blank, add, undo, redo} from './rules.js'

inks = {Ocean: '#2052ba', Coral: '#e84440', Leaf: '#147f56', Ink: '#302431'}

draw = (ctx, stroke) ->
  first = stroke.points[0]
  ctx.beginPath()
  if stroke.points.length is 1
    ctx.fillStyle = stroke.color
    ctx.arc first.x, first.y, stroke.width / 2, 0, Math.PI * 2
    ctx.fill()
  else
    ctx.lineWidth = stroke.width
    ctx.strokeStyle = stroke.color
    ctx.lineCap = 'round'
    ctx.lineJoin = 'round'
    ctx.moveTo first.x, first.y
    stroke.points.forEach (pt) -> ctx.lineTo pt.x, pt.y
    ctx.stroke()
```

Let Kofu draw a stable empty paper holder. On the first browser frame, insert a native canvas there and connect the pointer events. The browser captures one pointer so a release beyond the edge still ends the stroke.

```mamba
blueprint Brush inheritsFrom Komponent
  state: -> {book: blank(), color: inks.Ocean, width: 14}

  komponentGenesis: ->
    requestAnimationFrame =>
      pad = document.createElement 'canvas'
      pad.width = 960
      pad.height = 540
      pad.setAttribute 'aria-label', 'Drawing paper'
      document.querySelector('.paper').appendChild pad
      @pad = pad
      @paint()
      locate = (e) -> point pad.getBoundingClientRect(), e.clientX, e.clientY
      pad.onpointerdown = (e) =>
        return if @pending or e.button isnt 0
        pad.setPointerCapture e.pointerId
        @pointer = e.pointerId
        @pending = {color: @state.color, width: @state.width, points: [locate(e)]}
        @paint()
      pad.onpointermove = (e) =>
        return unless @pending and e.pointerId is @pointer
        @pending.points.push locate(e)
        @paint()
      pad.onpointerup = (e) =>
        return unless @pending and e.pointerId is @pointer
        stroke = @pending
        @pending = null
        @change add(@state.book, stroke)
      pad.onpointercancel = (e) =>
        return unless e.pointerId is @pointer
        @pending = null
        @paint()
```

The white rectangle goes into the image itself. Canvas pixels are transparent by default and the CSS paper color would disappear from the PNG.

```mamba
  change: (book) ->
    @setState {book}
    @paint()

  paint: ->
    ctx = @pad.getContext '2d'
    ctx.fillStyle = 'white'
    ctx.fillRect 0, 0, 960, 540
    @state.book.strokes.forEach (stroke) -> draw ctx, stroke
    draw ctx, @pending if @pending

  save: ->
    link = document.createElement 'a'
    link.download = 'brush-club.png'
    link.href = @pad.toDataURL 'image/png'
    link.click()
```

Store the new width as a number. Each stroke takes a snapshot of the chosen color and width at pointer down, so old strokes keep their original ink.

```mamba
  present: ->
    book = @state.book
    main =>
      header =>
        span 'Code Come Up  /  22'
        span '960 × 540 px'
      div '.row', =>
        h1 'Brush Club'
        button '.primary', {onclick: => @save()}, 'Save PNG'
      div '.actions.tools', =>
        Object.keys(inks).forEach (name) =>
          color = inks[name]
          attrs =
            style: "--swatch:#{color}"
            'aria-pressed': color is @state.color
            onclick: => @setState {color}
          button '.swatch', attrs, name
        label =>
          span "Width #{@state.width} "
          input {type: 'range', min: 2, max: 48, value: @state.width, oninput: (e) => @setState {width: Number(e.target.value)}}
      div {className: 'paper'}
      div '.row', =>
        div '.actions', =>
          button {disabled: not book.strokes.length, onclick: => @change undo(book)}, 'Undo'
          button {disabled: not book.spare, onclick: => @change redo(book)}, 'Redo'
        span '.tag', "Strokes • #{book.strokes.length}"
      p '.hint', 'Drag to draw. Tap once for a dot. Save before leaving.'

mount Brush, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4622/). **Draw two strokes, undo the last one and open the exported PNG.**

1. Pick **Ocean** and width 14. Draw one long wave. Change to **Coral** and add a dot with a single tap. Look for two strokes.
2. Press **Undo** once. Show the whole dot disappearing and the original wave retaining its blue ink. Press **Save PNG**.
3. Open the downloaded `brush-club.png` in a browser tab. Check that the paper is white, the wave is intact and the image is 960 × 540. Drag past the canvas edge on the next take to test pointer capture.

## 7 / Viewer challenge

**Add redo for a single stroke.**

What should happen to a redo after a fresh brushstroke?

**Solution.** Keep a single `spare` in the history object. Undo replaces it, Redo consumes it and adding a new stroke clears it. Try Undo, Redo, Undo, then draw a new mark. Redo should be unavailable. We implement this policy in the rules and wire it to the button below.

## 8 / Restore and rehearse deployment

Save a copy if you like the sketch, then refresh for blank paper. Reloading also clears the spare.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4722 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4722/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
