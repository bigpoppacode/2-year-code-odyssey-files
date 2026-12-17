# Session Bell

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 37 · Elapsed time with MambaScript and Kofu**

## Will the timer still be right if I switch tabs?

Start a twelve-second timer and leave the tab. Suppose the browser delivers only one update while you’re away for seven seconds. A counter might still say eleven. You should have five seconds left.

![Switch tabs during a short timer and compare the remaining time with a clock.](images/proof.png)

Set work and break lengths, pause for interruptions and count completed sessions. Switch tabs and come back to the right time.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-timer
cd my-timer
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4637/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-timer` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

Write down a finish time before switching tabs. Start at 10,000 milliseconds with twelve seconds of work and the finish line is 22,000. Back at 17,000, subtract once to get 5,000. At 23,000 the difference is negative. Clamp it to zero, count one completed work session and queue a break. Each new phase waits for a deliberate start.

## 3 / Write the rules

Replace **`src/rules.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Keep a duration for each phase, one remainder and one deadline. Only a running clock has a live deadline. When it expires, the opposite phase starts in a waiting state.

```mamba
fresh = (work = 1500, rest = 300) ->
  {work, rest, phase: 'Work', left: work * 1000, deadline: 0, count: 0, paused: no}

lengthOf = (timer) ->
  if timer.phase is 'Work' then timer.work otherwise timer.rest

read = (timer, now) ->
  return timer unless timer.deadline
  left = Math.max 0, timer.deadline - now
  return Object.assign({}, timer, {left}) if left > 0
  finished = timer.phase is 'Work'
  phase = if finished then 'Break' otherwise 'Work'
  count = timer.count + (if finished then 1 otherwise 0)
  next = Object.assign {}, timer, {phase, count, deadline: 0, paused: no}
  next.left = lengthOf(next) * 1000
  next
```

Pressing Pause samples the actual time first. If that sample completed a phase, return the new waiting state. Resume adds only the remaining time to the new reading.

```mamba
toggle = (timer, now) ->
  if timer.deadline
    current = read timer, now
    return current unless current.deadline
    return Object.assign {}, current, {deadline: 0, paused: yes}
  Object.assign {}, timer, {deadline: now + timer.left, paused: no}

format = (ms) ->
  seconds = Math.ceil ms / 1000
  pad = (n) -> String(n).padStart 2, '0'
  pad(Math.floor(seconds / 60)) + ':' + pad(seconds % 60)

share {fresh, lengthOf, read, toggle, format}
```

## 4 / Catch a bug

A delayed update might arrive after the user has already pressed Pause. If the deadline passed, credit the session exactly once. Read the clock before acting on a button. Keep the remaining milliseconds during pauses and round up only when formatting the display.

Replace **`test.mamba`** with this listing.

Skip the intermediate ticks entirely. Test a minute-long pause, a late return and the instant when Pause meets the deadline.

```mamba
grab assert from 'node:assert/strict'
grab {fresh, read, toggle, format} from './src/rules.mamba'

run = toggle fresh(12, 4), 10000
assert.equal run.deadline, 22000
assert.equal read(run, 17000).left, 5000
pause = toggle run, 16000
assert.equal read(pause, 76000).left, 6000
again = toggle pause, 76000
assert.equal again.deadline, 82000
rest = read again, 90000
assert.equal rest.phase, 'Break'
assert.equal rest.count, 1
assert.equal read(rest, 120000).count, 1
work = read toggle(rest, 120000), 124000
assert.equal work.phase, 'Work'
assert.equal work.count, 1
assert.equal toggle(run, 22000).count, 1
assert.equal format(1), '00:01'
assert.equal format(1500000), '25:00'
present 'Deadline, interruption and session counts passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Refresh when the tab becomes visible as well as on the regular interval. Waiting and paused timers return the same object, so they can skip redraws.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, p, span, button, input, label, form} from '@codecomeup/kofu/view'
grab {fresh, lengthOf, read, toggle, format} from './rules.js'

blueprint Bell inheritsFrom Komponent
  state: -> {timer: fresh(), version: 0}

  komponentGenesis: ->
    update = =>
      timer = read @state.timer, Date.now()
      @setState {timer} unless timer is @state.timer
    setInterval update, 200
    document.addEventListener 'visibilitychange', update

  apply: (event) ->
    event.preventDefault()
    fields = event.target.elements
    work = Number fields.work.value
    rest = Number fields.rest.value
    timer = Object.assign {}, @state.timer, {work, rest, paused: no, deadline: 0}
    timer.left = lengthOf(timer) * 1000
    @setState {timer}

  reset: ->
    @setState {timer: fresh(), version: @state.version + 1}
```

Give the form a new key on reset so its editable values also reset. Keep the fields uncontrolled between resets. A running clock locks the settings.

```mamba
  field: (name, title, seconds, disabled) ->
    label =>
      span title
      input {type: 'number', name, placeholder: String(seconds), min: 1, max: 5999, required: yes, disabled}

  present: ->
    t = @state.timer
    running = Boolean t.deadline
    action = if running then 'Pause' otherwise 'Start'
    action = 'Resume' if t.paused
    ratio = t.left / (lengthOf(t) * 1000)
    main =>
      header =>
        span 'Code Come Up  /  37'
        span "Sessions • #{t.count}"
      div '.row', =>
        h1 'Session Bell'
        button {onclick: => @reset()}, 'Reset all'
      div '.clock', =>
        span '.tag', t.phase
        div '.digits', format(t.left)
        div '.rail', =>
          div {className: 'fill', style: "width:#{ratio * 100}%"}
        button '.primary', {onclick: => @setState {timer: toggle(t, Date.now())}}, action
```

Keep values between 1 and 5,999 whole seconds so the clock fits two minute digits. Display the applied lengths independently of the edit fields.

```mamba
      p '.status', "Work #{format(t.work * 1000)}  /  Break #{format(t.rest * 1000)}"
      form {key: String(@state.version), onsubmit: (e) => @apply e}, =>
        @field 'work', 'Work seconds', t.work, running
        @field 'rest', 'Break seconds', t.rest, running
        button {disabled: running}, 'Apply lengths'
      p '.hint', 'Enter both lengths in seconds. Applying restarts this phase. Start the next phase when ready.'

mount Bell, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4637/). **Switch tabs during a short timer and compare the remaining time with a clock.**

1. Set Work to **12** seconds and Break to **4**. Choose **Apply lengths**. The display reads 00:12. Start a separate stopwatch, press **Start** and switch tabs.
2. After about seven seconds return to the timer. Compare the stopwatch to the roughly five seconds remaining. At twelve seconds the count becomes one and the four-second break waits for you.
3. Start the break. When it finishes, show that the work count is still one. Apply lengths restarts the current phase. Reset all restores 25 minutes of work, five minutes of rest and a zero count.

## 7 / Viewer challenge

**Pause midway and resume after a minute.**

Will a one-minute interruption spend any work time?

**Solution.** Apply a twelve-second work phase. Press Pause around 00:06. Wait a minute. Resume builds a fresh deadline from the current time plus the stored remainder. Watch it finish in about six seconds. The test uses the same minute-long gap with invented timestamps, so it runs instantly.

## 8 / Restore and rehearse deployment

Use Reset all before another recording. The timer survives tab switches while the page stays loaded. Reloading clears it, and changing the device clock can affect a running deadline.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4737 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4737/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
