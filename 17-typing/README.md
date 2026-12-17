# Speed Copy

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 17 · Timing and accuracy with MambaScript and Kofu**

## When does the clock start?

Sit still for five seconds. You’ve typed nothing. Should the speedometer already be charging you for that pause? We’ll give the writer a chance to read the line and put their hands on the keys.

![Wait before the first key, mistype one letter and fix it. Show when the clock started.](images/proof.png)

Start the clock on the first keystroke. Highlight mistakes as you type, then compare speed and accuracy across attempts.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-typing
cd my-typing
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4617/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-typing` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

Suppose you copy 25 characters in ten seconds. Using five characters per word, that’s five words in one sixth of a minute, or 30 WPM. Starting five seconds early drops the same performance to 20 WPM. Count every inserted character toward accuracy, including the ones you later erase. Backspace costs time but contributes no character.

## 3 / Write the rules

Replace **`src/rules.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

A missing timestamp and a real timestamp of zero mean different things. Use an explicit sentinel. Reject edits that replace the middle of the input or add several characters at once.

```mamba
line = 'Bright stars above the city.'

fresh = -> {text: '', start: -1, end: -1, typed: 0, errors: 0}

edit = (run, text, now) ->
  return run if run.end >= 0
  old = run.text
  return Object.assign({}, run, {text}) if old.length and text is old.slice(0, -1)
  return run unless text.startsWith(old) and text.length is old.length + 1
  return run if text.length > line.length
  start = if run.start < 0 then now otherwise run.start
  end = if text is line then now otherwise -1
  errors = run.errors
  errors += 1 if text[old.length] isnt line[old.length]
  {text, start, end, errors, typed: run.typed + 1}
```

Freeze elapsed time at completion. Divide by five for words and multiply by 60,000 for minutes when the clock supplies milliseconds.

```mamba
stats = (run, now) ->
  stop = if run.end < 0 then now otherwise run.end
  ms = if run.start < 0 then 0 otherwise stop - run.start
  wpm = if ms > 0 then Math.round(run.text.length * 12000 / ms) otherwise 0
  accuracy = if run.typed then Math.round(100 * (1 - run.errors / run.typed)) otherwise 100
  {wpm, accuracy, seconds: (ms / 1000).toFixed(1)}

share {line, fresh, edit, stats}
```

## 4 / Catch a bug

A finished copy is always spelled perfectly in this exercise. Computing accuracy from the final text alone would show 100% every time. Keep a count of insertions and wrong insertions separately. A synthetic clock lets us test the arithmetic without waiting.

Replace **`test.mamba`** with this listing.

Simulate a delayed first key followed by a correction. The clock must keep running even if the field becomes empty again.

```mamba
grab assert from 'node:assert/strict'
grab {line, fresh, edit, stats} from './src/rules.mamba'

run = fresh()
assert.equal stats(run, 5000).seconds, '0.0'
assert.equal edit(run, line, 5000), run
run = edit run, 'X', 5000
run = edit run, '', 6000
assert.equal run.start, 5000
forEvery letter in line.split('')
  run = edit run, run.text + letter, 15000
assert.deepEqual stats(run, 90000), {wpm: 34, accuracy: 97, seconds: '10.0'}
assert.equal edit(run, '', 91000), run
present 'Delayed start, correction and finish passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Capture the timestamp inside the input event. The interval only requests fresh readings for the screen. Stop it when a run finishes.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, h2, p, span, button, input} from '@codecomeup/kofu/view'
grab {line, fresh, edit, stats} from './rules.js'

blueprint Speed inheritsFrom Komponent
  state: -> {run: fresh(), now: 0, history: []}

  type: (event) ->
    now = performance.now()
    old = @state.run
    run = edit old, event.target.value, now
    event.target.value = run.text if event.target.value isnt run.text
    return if old is run
    history = @state.history
    if old.start < 0
      tick = => @setState {now: performance.now()}
      @clock = setInterval tick, 100
    if run.end >= 0
      clearInterval @clock
      history = [stats(run, now)].concat history
    @setState {run, now, history}

  again: ->
    clearInterval @clock
    @setState {run: fresh(), now: 0}
    setTimeout (-> document.querySelector('input').focus()), 0
```

Describe each position using the target letter, even during a mistake. The field below shows what the writer actually typed.

```mamba
  readings: (values) ->
    div '.score', =>
      span "#{values.seconds}s"
      span "#{values.wpm} WPM"
      span "#{values.accuracy}%"

  present: ->
    run = @state.run
    note = 'Waiting for first character'
    note = 'Clock running' if run.start >= 0
    note = 'Complete' if run.end >= 0
    main =>
      header =>
        span 'Code Come Up  /  17'
        span 'Typing test'
      div '.row', =>
        h1 'Speed Copy'
        button '.primary', {onclick: => @again()}, 'Run again'
      div '.card', =>
        div '.row', =>
          span '.tag', note
          span '.tag', 'Time / speed / accuracy'
        div '.stat', => @readings stats(run, @state.now)
        div '.quote', =>
          line.split('').forEach (letter, i) ->
            mark = ''
            if i < run.text.length
              mark = if run.text[i] is letter then 'good' otherwise 'bad'
            span {className: mark}, letter
```

Continue inside the white card. After the input, move back one indentation level to print the scorecard beneath it.

```mamba
        input {
          value: run.text
          disabled: run.end >= 0
          'aria-label': 'Copy the line'
          placeholder: 'Type the line here'
          spellcheck: 'false'
          autocomplete: 'off'
          onpaste: (e) -> e.preventDefault()
          oninput: (e) => @type e
        }
        p '.hint', 'Type at the end. Backspace to fix mistakes. Each wrong letter counts.'
      h2 'Attempts · newest first'
      if @state.history.length is 0
        p 'Finish the line to record your first attempt.'
      @state.history.forEach (entry) => @readings entry

mount Speed, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4617/). **Wait before the first key, mistype one letter and fix it. Show when the clock started.**

1. Click the typing field. Wait five seconds. Point to **Waiting for first character** and the zero reading.
2. Type **X**. Pause on the red underline and the running clock, then Backspace and copy the line exactly. Show the result below 100% even though the final line is correct.
3. Hit **Run again** and repeat without an error. Compare the two history entries. Timing starts on the first accepted character input, including spaces. The exercise uses an append-only field with Backspace. Paste and multi-character edits do not advance it.

## 7 / Viewer challenge

**Offer a second run of the same passage.**

How can we keep the passage and the scorecard while clearing the clock?

**Solution.** The **Run again** handler in section 5 replaces only `run` and `now`. The passage is a module constant and the history lives beside the run in Kofu state. Finish twice and check the newest attempt appears first.

## 8 / Restore and rehearse deployment

Refresh to clear the in-memory scorecard and return to a waiting clock.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4717 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4717/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
