# Crew Board

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 13 · Persistent ordering with MambaScript and Kofu**

## Will my cards stay in order after a refresh?

A show has three credits. You finish the music last, but the music credit belongs between the host and the camera operator. Can a board remember that distinction when the browser closes?

![Move a card into the middle of Done and reload.](images/proof.png)

Create task cards, drag them from To Do to Done and reopen the board to find them in the same order.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-kanban
cd my-kanban
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4613/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-kanban` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

Label the cards A, B and C. Done holds A and C. Drag B onto C. Give the move a destination lane and the ID of the card it should precede. The resulting lane reads A, B, C. This recipe survives duplicate titles and reordering within a lane.

## 3 / Write the rules

Replace **`src/rules.mamba`** with this listing.

Represent each column as an ordered array. IDs stay fixed across drag, storage and reload. A fresh task gets a UUID in the browser.

```mamba
sample = ->
  [
    [{id: 'mix', title: 'Mix music'}]
    []
    [{id: 'host', title: 'Credit host'}, {id: 'cam', title: 'Credit camera'}]
  ]

move = (board, id, lane, before = '') ->
  card = board.flat().find (item) -> item.id is id
  return board unless card and board[lane] and id isnt before
  copy = board.map (column) -> column.filter (item) -> item.id isnt id
  target = copy[lane]
  spot = target.findIndex (item) -> item.id is before
  target.splice (if spot < 0 then target.length otherwise spot), 0, card
  copy

share {sample, move}
```

## 4 / Catch a bug

Removing a card shifts every later index in its column. An old index can place the card one slot too low. Try moving A before C in a lane that starts A, B, C. Look up C only after removing A.

Replace **`test.mamba`** with this listing.

Round-trip the data through JSON just as local storage does. Then check a same-column move and a drop onto itself.

```mamba
grab assert from 'node:assert/strict'
grab {sample, move} from './src/rules.mamba'

start = sample()
done = move start, 'mix', 2, 'cam'
ids = (board) -> board[2].map (item) -> item.id
assert.deepEqual ids(JSON.parse(JSON.stringify(done))), ['host', 'mix', 'cam']
assert.deepEqual ids(start), ['host', 'cam']
assert.deepEqual ids(move(done, 'host', 2, 'cam')), ['mix', 'host', 'cam']
assert.equal move(done, 'cam', 2, 'cam'), done
assert.deepEqual ids(move(done, 'mix', 2)), ['host', 'cam', 'mix']
present 'Insertion, reordering and reload passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Give this board its own storage key. Keep the app usable if the browser blocks storage and make that limitation visible.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, h2, p, span, strong, button, input, form} from '@codecomeup/kofu/view'
grab {sample, move} from './rules.js'

storageKey = 'ccu.crew.v1'
names = ['To Do', 'In Progress', 'Done']

blueprint Crew inheritsFrom Komponent
  state: ->
    try
      board = JSON.parse localStorage.getItem(storageKey)
      {board: board or sample(), note: 'Local board'}
    catch error
      {board: sample(), note: 'Could not read storage'}

  save: (board) ->
    note = 'Saved on this browser'
    try
      localStorage.setItem storageKey, JSON.stringify(board)
    catch error
      note = 'Storage blocked • changes in memory only'
    @setState {board, note}

  add: (event) ->
    event.preventDefault()
    field = event.target.elements.task
    title = field.value.trim()
    return unless title
    board = @state.board.slice()
    board[0] = board[0].concat [{id: crypto.randomUUID(), title}]
    field.value = ''
    @save board
```

Allow the drop on the parent lane. A drop on a card must stop there, or it will bubble to the lane and append the task a second time.

```mamba
  drop: (event, lane, before) ->
    event.preventDefault()
    event.stopPropagation()
    id = event.dataTransfer.getData 'text/plain'
    @save move(@state.board, id, lane, before)

  task: (card, lane, i) ->
    column = @state.board[lane]
    shift = (to, j) =>
      anchor = (column[j] or {}).id
      @save move(@state.board, card.id, to, anchor)
    arrow = (symbol, label, disabled, to, j) ->
      button {disabled, 'aria-label': "#{label} #{card.title}", onclick: -> shift to, j}, symbol
    attrs =
      key: card.id
      draggable: 'true'
      ondragstart: (e) -> e.dataTransfer.setData 'text/plain', card.id
      ondrop: (e) => @drop e, lane, card.id
    div '.card.task', attrs, =>
      strong card.title
      div '.actions', =>
        arrow '←', 'Left', lane is 0, lane - 1
        arrow '↑', 'Up', i is 0, lane, i - 1
        arrow '↓', 'Down', i is column.length - 1, lane, i + 2
        arrow '→', 'Right', lane is 2, lane + 1
```

Render the lane even when it is empty. A user can still drop a card there.

```mamba
  present: ->
    main =>
      header =>
        span 'Code Come Up  /  13'
        span @state.note
      div '.row', =>
        h1 'Crew Board'
        button {onclick: => @save sample()}, 'Sample board'
      form {onsubmit: (e) => @add e}, =>
        input {name: 'task', 'aria-label': 'Task', placeholder: 'New production task', maxlength: 100}
        button '.primary', 'Add card'
      div '.lanes', =>
        @state.board.forEach (column, lane) =>
          attrs =
            ondragover: (e) -> e.preventDefault()
            ondrop: (e) => @drop e, lane
          div '.lane', attrs, =>
            div '.row', =>
              h2 names[lane]
              span '.tag', String column.length
            column.forEach (card, i) => @task card, lane, i
      p '.hint', 'Drop onto a card to insert before it, or below to append. Arrows also move cards. Sample board replaces all tasks.'

mount Crew, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4613/). **Move a card into the middle of Done and reload.**

1. On the sample board, drag **Mix music** by its title onto **Credit camera**. Confirm Done reads Credit host, Mix music, Credit camera.
2. Reload. The same sequence should appear. Add **Publish cut** in the top field. Drag it into the empty area at the bottom of Done to append it.
3. Select **Sample board** to replace these practice cards with the original three. Use a separate browser profile for recording so you keep your own tasks.

## 7 / Viewer challenge

**Support the same move with the keyboard.**

Cover the mouse. Can you reproduce the first shot?

**Solution.** Tab to the arrow controls on Mix music. Activate **→** twice to append it to Done, then **↑** once to insert it before Credit camera. Tab back to that card after a lane change if the browser loses focus. The arrows call the very same function as drop. To move down one slot, target the card two positions ahead, or the lane end.

## 8 / Restore and rehearse deployment

Use Sample board after the demo. The browser stores one board per origin. Expect fresh sample data on the rehearsal port.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4713 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4713/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
