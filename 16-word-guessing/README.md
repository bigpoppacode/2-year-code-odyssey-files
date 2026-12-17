# Letter Press

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 16 · Letter frequency with MambaScript and Kofu**

## How many yellows should a repeated letter get?

One L is hiding in APPLE. Two Ls turn up in ALLEY to claim the same yellow ticket. If your code asks only whether the answer contains an L, both walk away with a prize.

![Use APPLE as the answer and ALLEY as the guess. Only one L should earn a yellow clue.](images/proof.png)

Give players six tries to find a five-letter word. Color each clue correctly, even when a guess repeats a letter.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-word-guessing
cd my-word-guessing
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4616/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-word-guessing` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

Write APPLE on paper. Cross off the exact A first. That leaves P, P, L and E. Spend the L on the second tile of ALLEY. The third tile comes up empty. E still earns yellow. Y gets nothing. In this classroom game any five English letters make a guess, so you can deliberately stress the scoring code.

## 3 / Write the rules

Replace **`src/rules.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Keep unused answer letters in a small array. Removing one copy at a time gives repeated letters the right budget.

```mamba
score = (answer, guess) ->
  spare = []
  tiles = guess.split('').map (letter, i) ->
    return 'hit' if answer[i] is letter
    spare.push answer[i]
    'miss'
  tiles.map (mark, i) ->
    return mark if mark is 'hit'
    slot = spare.indexOf guess[i]
    return 'miss' if slot < 0
    spare.splice slot, 1
    'near'
```

Let the rule layer decide whether a guess uses up an attempt. A win on the sixth try still counts as a win.

```mamba
deal = (answer) -> {answer, rows: [], result: ''}

submit = (game, text) ->
  return game if game.result
  return game unless /^[A-Za-z]{5}$/.test text
  guess = text.toUpperCase()
  answer = game.answer
  rows = game.rows.concat [{guess, marks: score(answer, guess)}]
  result = ''
  if guess is answer
    result = "Solved in #{rows.length}!"
  else if rows.length is 6
    result = "Answer • #{answer}"
  {answer, rows, result}

share {deal, submit, score}
```

## 4 / Catch a bug

Try LLLLL. If we spend the L on tile one, there’s nothing left for the exact match on tile four. That makes a great reason to check exact matches in their own pass.

Replace **`test.mamba`** with this listing.

Test both the budget and the lock. A rejected input should return the very same game object.

```mamba
grab assert from 'node:assert/strict'
grab {deal, submit, score} from './src/rules.mamba'

assert.deepEqual score('APPLE', 'ALLEY'), ['hit', 'near', 'miss', 'near', 'miss']
assert.deepEqual score('APPLE', 'LLLLL'), ['miss', 'miss', 'miss', 'hit', 'miss']
game = deal 'APPLE'
assert.equal submit(game, 'A!'), game
while game.rows.length < 5
  game = submit game, 'ALLEY'
assert.equal submit(game, 'apple').result, 'Solved in 6!'
lost = submit game, 'zzzzz'
assert.equal lost.result, 'Answer • APPLE'
assert.equal submit(lost, 'APPLE'), lost
present 'Repeated clues and both endings passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Read the input once on submit. Leave it in place when the word is too short so the player can finish typing.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, h2, p, span, button, input, form, aside} from '@codecomeup/kofu/view'
grab {deal, submit} from './rules.js'

symbols = {hit: '✓', near: '↔', miss: '×'}
words = ['BLOOM', 'RIVER', 'MUSIC', 'LEMON', 'SHEEP', 'BRUSH']

blueprint Press inheritsFrom Komponent
  state: -> {game: deal('APPLE'), note: 'Guess a five-letter word.'}

  enter: (event) ->
    event.preventDefault()
    field = event.target.elements.word
    game = submit @state.game, field.value
    if game is @state.game
      @setState {note: 'Use five letters A–Z.'}
      return
    field.value = ''
    field.focus()
    @setState {game, note: "#{6 - game.rows.length} tries left"}

  restart: (practice) ->
    choices = words.filter (word) => word isnt @state.game.answer
    answer = if practice then 'APPLE' otherwise choices[Math.floor(Math.random() * choices.length)]
    document.querySelector('input').value = ''
    @setState {game: deal(answer), note: 'Guess a five-letter word.'}
```

Print six strips even before the first guess. Fill only the ones we have scored. The small symbol and the text label both explain the tile.

```mamba
  strip: (row) ->
    div '.strip', =>
      forEvery i in [0,1,2,3,4]
        if row
          mark = row.marks[i]
          div {className: "tile #{mark}", 'aria-label': "#{row.guess[i]} #{mark}"}, =>
            span symbols[mark]
            div row.guess[i]
        else
          div {className: 'tile'}
```

Put the input and submit button inside a form so Enter and a click share one path. A new game gets a clean form.

```mamba
  present: ->
    game = @state.game
    note = @state.note
    locked = Boolean game.result
    main =>
      header =>
        span 'Code Come Up  /  16'
        span 'Six attempts'
      h1 'Letter Press'
      div '.stage', =>
        div '.card', =>
          forEvery i in [0,1,2,3,4,5]
            @strip game.rows[i]
          form {onsubmit: (e) => @enter e}, =>
            input {name: 'word', maxlength: 5, autocomplete: 'off', 'aria-label': 'Guess', disabled: locked, autofocus: yes}
            button '.primary', {disabled: locked}, 'Guess'
        aside =>
          h2 'Clue key'
          span '.hit', '✓  Exact'
          span '.near', '↔  Elsewhere'
          span '.miss', '×  Used or absent'
          p '.status', {role: 'status'}, game.result or note
          div '.actions', =>
            button {onclick: => @restart yes}, 'Practice'
            button {onclick: => @restart no}, 'New word'

mount Press, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4616/). **Use APPLE as the answer and ALLEY as the guess. Only one L should earn a yellow clue.**

1. Keep the practice answer off the screen. Type **ALLEY** and press Enter. Count the gold tiles with L in them. Just one. The small symbols repeat the color information.
2. Type **APPLE** to win in two. Try entering another word. The result should stay put.
3. Reset with **Practice**. Submit **ZZZZZ** six times. Point to the answer reveal, then use **New word** to start a different round.

## 7 / Viewer challenge

**Write a guess that exhausts both Ps.**

Try to spend both Ps while leaving a third P unpaid.

**Solution.** Guess **PUPPY** against APPLE. The third tile is an exact P, the first tile takes the remaining P and the fourth tile misses. Expect `near, miss, hit, miss, miss`. Add `assert.deepEqual score('APPLE', 'PUPPY'), ['near', 'miss', 'hit', 'miss', 'miss']` above the final message in the test and rerun it.

## 8 / Restore and rehearse deployment

Delete the extra assertion after the challenge if you want to match the answer key. Practice always restores APPLE.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4716 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4716/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
