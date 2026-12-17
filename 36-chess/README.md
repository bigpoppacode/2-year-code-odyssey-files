# Quiet Knight

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 36 · Rules integration with MambaScript and Kofu**

## Why can’t I move this piece?

There’s a black bishop on b4, a white knight on c3 and a white king on e1. Take the knight away. The bishop can now see all the way to the king. That’s a pin. How many destination squares should the knight get?

![Play f3, e5, g4, Qh4. Confirm the checkmate message and lock the board.](images/proof.png)

Play a friend on one board. Use a chess rules library to highlight legal moves, handle special moves and announce checkmate or a draw.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-chess
cd my-chess
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4636/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-chess` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

Try the pin with e2–e4, e7–e5, b1–c3, f8–b4, d2–d3 and a7–a6. Select c3. With d2 clear, the engine offers zero moves. Our job is to translate clicks into questions for chess.js 1.4.0, pinned in this starter. It owns the legal position. Kofu owns the current selection and what the players see.

## 3 / Write the rules

Replace **`src/rules.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Create square names in reading order, starting at a8. Use verbose legal moves so a destination can carry several promotion choices.

```mamba
grab {Chess} from 'chess.js'

squares = Array.from {length: 64}, (value, i) ->
  'abcdefgh'[i % 8] + String(8 - Math.floor(i / 8))

start = (fen) -> if fen then make Chess(fen) otherwise make Chess()

options = (game, square) ->
  return [] if not square or game.isGameOver()
  game.moves {square, verbose: yes}

play = (game, from, to, promotion = 'q') ->
  valid = options(game, from).some (move) ->
    move.to is to and (not move.promotion or move.promotion is promotion)
  return no unless valid
  game.move {from, to, promotion}
  yes
```

After checkmate the side to move has lost. Checkmate gets priority over the ordinary check announcement. A draw locks the board too.

```mamba
status = (game) ->
  white = game.turn() is 'w'
  side = if white then 'White' otherwise 'Black'
  if game.isCheckmate()
    winner = if white then 'Black' otherwise 'White'
    return "Checkmate • #{winner} wins"
  return 'Draw • stalemate' if game.isStalemate()
  return 'Draw • repetition' if game.isThreefoldRepetition()
  return 'Draw' if game.isDraw()
  if game.isCheck() then "#{side} in check" otherwise "#{side} to play"

share {squares, start, options, play, status}
```

## 4 / Catch a bug

Rebuilding a game from a single position after every click loses the history required to detect threefold repetition. Keep one live engine. During replay, create a separate read-only board from the selected move’s saved position. Never send a replay click to the live engine.

Replace **`test.mamba`** with this listing.

Test an illegal move and a fast mate first. Then use short legal positions for castling, promotion and a draw. The en passant test starts from the regular board.

```mamba
grab assert from 'node:assert/strict'
grab {start, options, play, status} from './src/rules.mamba'

game = start()
assert.equal play(game, 'e2', 'e5'), no
forEvery move in ['f3','e5','g4','Qh4']
  game.move move
assert.equal status(game), 'Checkmate • Black wins'
assert.deepEqual options(game, 'e1'), []
assert.equal play(game, 'a2', 'a3'), no
assert.equal start(game.history({verbose: yes})[0].after).turn(), 'b'

castle = start '4k3/8/8/8/8/8/8/4K2R w K - 0 1'
assert.equal play(castle, 'e1', 'g1'), yes
assert.equal castle.get('f1').type, 'r'
promotion = start '4k3/P7/8/8/8/8/8/4K3 w - - 0 1'
assert.equal play(promotion, 'a7', 'a8', 'n'), yes
assert.equal promotion.get('a8').type, 'n'
assert.equal status(promotion), 'Draw'
capture = start()
forEvery move in ['e4','a6','e5','d5']
  capture.move move
assert.equal play(capture, 'e5', 'd6'), yes
assert.equal Boolean(capture.get('d5')), no
pin = start()
forEvery move in ['e4','e5','Nc3','Bb4','d3','a6']
  pin.move move
assert.deepEqual options(pin, 'c3'), []
present 'Mate, pin, castle, promotion, draw and en passant passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Use two sets of symbols. Ask for a promotion choice before committing a move onto the final rank. If a destination is illegal, treat the click as a possible new selection.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, h2, p, span, button, aside} from '@codecomeup/kofu/view'
grab {squares, start, options, play, status} from './rules.js'

icons =
  w: {p: '♙', r: '♖', n: '♘', b: '♗', q: '♕', k: '♔'}
  b: {p: '♟', r: '♜', n: '♞', b: '♝', q: '♛', k: '♚'}
pieces = {p: 'Pawn', r: 'Rook', n: 'Knight', b: 'Bishop', q: 'Queen', k: 'King'}
fresh = -> {game: start(), from: '', target: '', review: -1}

blueprint Match inheritsFrom Komponent
  state: -> fresh()

  pick: (square, promotion) ->
    game = @state.game
    from = @state.from
    return if game.isGameOver() or @state.review >= 0
    moves = options(game, from).filter (move) -> move.to is square
    if moves.length and moves[0].promotion and not promotion
      @setState {target: square}
      return
    if play(game, from, square, promotion)
      @setState {game, from: '', target: ''}
    else
      piece = game.get square
      selected = if piece and piece.color is game.turn() then square otherwise ''
      @setState {from: selected, target: ''}
```

Square labels describe the contents. The green outline marks legal moves from the selected square. Disable every square during review, promotion choice or a terminal position.

```mamba
  square: (game, square, i, moves, locked) ->
    piece = game.get square
    face = ''
    label = square
    if piece
      color = if piece.color is 'w' then 'White' otherwise 'Black'
      label += " #{color} #{pieces[piece.type]}"
      face = icons[piece.color][piece.type]
    name = if (i + Math.floor(i / 8)) % 2 then 'dark' otherwise 'light'
    name += ' selected' if square is @state.from
    name += ' legal' if moves.some((move) -> move.to is square)
    button {className: name, disabled: locked, 'aria-label': label, onclick: => @pick square}, =>
      div face
      span square

  reviewMove: (index) ->
    @setState {review: index, from: '', target: ''}
```

Use the live history for both views. Replaying a move changes only the board we display.

```mamba
  present: ->
    live = @state.game
    history = live.history {verbose: yes}
    index = @state.review
    replay = index >= 0
    game = if replay then start(history[index].after) otherwise live
    moves = options game, @state.from
    locked = replay or game.isGameOver() or Boolean(@state.target)
    main =>
      header =>
        span 'Code Come Up  /  36'
        span 'Local chess'
      div '.row', =>
        h1 'Quiet Knight'
        button {onclick: => @setState fresh()}, 'New game'
      p '.status', {role: 'status'}, if replay then "Replay • #{history[index].san}" otherwise status(game)
      div '.layout', =>
        div '.board', =>
          squares.forEach (square, i) => @square game, square, i, moves, locked
        aside =>
          if @state.target
            h2 'Promote to'
            div '.actions', =>
              ['q','r','b','n'].forEach (kind) =>
                button '.primary', {onclick: => @pick @state.target, kind}, pieces[kind]
          else if @state.from
            p "#{@state.from} • #{moves.length} legal moves"
          h2 'Move history'
          div '.moves', =>
            history.forEach (move, i) =>
              turn = Math.floor(i / 2) + 1
              dots = if i % 2 then '...' otherwise '.'
              button {'aria-pressed': index is i, onclick: => @reviewMove i}, "#{turn}#{dots} #{move.san}"
          if replay
            button '.primary', {onclick: => @reviewMove -1}, 'Live board'
          p '.hint', 'Select a piece, then a green square. Choose a move in history to replay it.'

mount Match, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4636/). **Play f3, e5, g4, Qh4. Confirm the checkmate message and lock the board.**

1. Click **New game**. Play f2 to f3, e7 to e5, g2 to g4 and d8 to h4. Read **Checkmate • Black wins** and point to the # in the last move.
2. Click a piece and verify the board stays locked. Select **1. f3** in the history and return with **Live board**. The result remains checkmate.
3. Reset to try the pin from section 2. For castling try e4, e5, Nf3, Nc6, Bc4, Nf6, then move the king from e1 to g1. The rook slides to f1. For en passant start over with e4, a6, e5, d5, then e5 to d6. The pawn on d5 disappears.

## 7 / Viewer challenge

**Replay the moves in a history panel.**

Can you replay the first move of a finished game without losing the ending?

**Solution.** Ask for verbose history. Each move supplies `after`, a FEN string describing the resulting board, and `san`, its short label. In the history handler below we save the chosen index. The review board uses that FEN and disables input. Return to the live engine by selecting index −1. The history remains available until New game.

## 8 / Restore and rehearse deployment

Choose Live board, then New game. The opening position reappears with White to play and no history.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4736 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4736/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
