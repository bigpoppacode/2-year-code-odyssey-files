# Side A

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

> **Two ways in.** For the full exercise, follow section 00 from an empty directory. To use the prepared workspace, read 00.1, then run the commands below from this guide’s folder. Use a fresh destination. This replaces the setup in 00.2 and 00.3.
>
> ~~~bash
> cp -R starter side-a
> cd side-a
> npm ci
> npm test && npm run build && npm start
> ~~~
>
> Visit http://127.0.0.1:4405/ and press **Make a prediction**. Stop with Ctrl+C. Start section 01 from inside `side-a`. When a step says to create a file that already exists, replace the starter contents completely. Keep any code the guide tells you to append. The starter test only checks the installation.

**Code Come Up · Build 07 · Build a Music Player in MambaScript and Kofu**

“You’ve got to hear the part at 45 seconds.” You’ve got a three-minute song in front of you, the clock is at zero and your friend is leaning over your shoulder. Where do you click?

![Side A ready at the quarter mark. Late Checkout is 3 minutes long, with 45 seconds on the clock.](images/quarter.png)

Now turn the phone sideways. The bar got longer. That part of the song didn’t move. How does the player know where you meant to go?

We’ll build a player for songs on your computer. You’ll load two files, skip ahead, rewind and move the second track to the top without interrupting the first. By the end you’ll know which decisions belong to your code and which ones the browser makes for you.

## 00 / Before you begin

### 00.1 / Put two songs on the desk

[Download both practice tracks](practice-tracks.zip) and extract the ZIP. If you’re reading the starter on disk, extract `practice-tracks.zip` beside this README. The two pieces were composed for this exercise. The archive also contains their optional MambaScript generator. You can use the audio as it is.

| Track | Length | Listen for |
| --- | --- | --- |
| Late Checkout.wav | 3:00 | Use the longer groove for the 45-second jump. |
| Window Seat.wav | 0:24 | The faster beat makes a track change easy to hear. |

Can you find 45 seconds without pressing Play? Try dragging first, then use the keyboard to land on exactly 25%.

If you brought your own tracks, pick audio your browser can play and that you have permission to use in your recording. Use the two WAVs to match the screenshots. Keep your file picker off camera until you’re in the right folder. Start with low speaker volume.

### 00.2 / Start in an empty directory

Use a Linux terminal with Bash, Node.js 24, npm 11, Python 3 for the static rehearsal, a browser and an editor. This guide was tested with Node 24.13.0 and npm 11.6.2. Check the versions first.

~~~bash
node --version
npm --version
python3 --version
~~~

Open a parent folder without a `side-a` directory. You’ll need internet access for installation. Stop if a command fails. Each `&&` continues only on success.

~~~bash
mkdir side-a &&
cd side-a &&
npm init -y &&
npm install --save-exact mambascript@2.0.4 @codecomeup/kofu@2.0.4 esbuild@0.25.12 &&
mkdir src public &&
printf 'node_modules/\nbuild/\npublic/player.js\n' > .gitignore
~~~

Open **side-a** in the editor and run all local commands from that directory. Keep `package.json` and `package-lock.json` together for repeat installs with `npm ci`. Leave the audio outside `public`. That directory is what we’ll send to a web server.

### 00.3 / Name the three jobs

~~~bash
npm pkg set 'scripts.test=mamba --strict test.mamba' 'scripts.build=mamba --strict -c --esm src/queue.mamba src/player.mamba -o build && esbuild build/player.js --bundle --minify --outfile=public/player.js' 'scripts.start=esbuild --servedir=public --serve=127.0.0.1:4405'
npm pkg get scripts
~~~

You should see `test`, `build` and `start`. We’ll run them once their files exist. Here’s the map after the first build.

~~~text
side-a/
  package.json
  package-lock.json
  test.mamba
  src/
    queue.mamba       time and track order
    player.mamba      Kofu and browser audio
  build/              generated JavaScript
  public/
    index.html
    style.css
    player.js         generated browser bundle
~~~

Use two spaces per indentation level. When I say **append**, add the block below the last one in that file, with a blank line between them. The Copy buttons keep indentation. The triple fences in the README stay out of your files.

## 01 / Turn a gesture into a number

### 01.1 / Read the bar in both directions

![The slider maps 0, 25, 50, 75 and 100 percent to 0:00, 0:45, 1:30, 2:15 and 3:00.](images/seek.svg)

A browser range input can report a value from zero to a hundred. That’s the percentage of the song we want. To **seek** means to jump to a time in the track. Divide the percentage by 100, then multiply by the recording’s length in seconds. Try the same quarter mark on the short song before you read on.

Create **src/queue.mamba**.

~~~mamba
clock = (seconds) ->
  return '0:00' unless Number.isFinite(seconds) and seconds > 0
  whole = Math.floor seconds
  minutes = Math.floor whole/60
  rest = String(whole % 60).padStart 2, '0'
  "#{minutes}:#{rest}"

# The slider runs from 0 to 100. The player runs in seconds.
seekTo = (percent, duration) ->
  return 0 unless Number.isFinite(duration) and duration > 0
  return 0 unless Number.isFinite percent
  fraction = Math.min(100, Math.max(0, percent)) / 100
  fraction * duration
~~~

`seekTo(25,24)` gives six seconds. The bar can have the same width and the same handle position as before. Only the duration changed.

Where does `1:05` come from? At 65.9 seconds, we’ve completed 65 whole seconds. One full minute leaves five seconds. `%` gives that remainder and `padStart` supplies the leading zero. We keep the real playback position as a number and format it only when somebody needs to read it.

Before the browser reads a file’s length, [duration](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/duration) can be `NaN`. The guard keeps that value off the clock. We’ll disable seeking until we have a finite, positive length.

### 01.2 / Decide what “next” means

Imagine pausing Late Checkout at 1:30 and moving Window Seat to the top of the queue. If the player remembers “row one,” which song will it claim you’re listening to?

![Window Seat takes the first row. Late Checkout is still the current track at 1:30 in row two.](images/order.svg)

Append to **src/queue.mamba**.

~~~mamba
# Keep each queue entry intact when its position changes.
toFront = (tracks, entry) ->
  return tracks unless tracks.includes entry
  [entry].concat tracks.filter((item) -> item isnt entry)

neighbor = (tracks, current, delta) ->
  index = tracks.indexOf current
  return nothing if index < 0
  tracks[index + delta] or nothing

share {clock, seekTo, toFront, neighbor}
~~~

Every selection gets its own small object containing a name and a file. The current track points to one of those objects. `toFront` makes a new list containing the very same objects in a different order. Read the array methods in order. `includes` checks that we have the selected entry. `filter` keeps the others. `concat` puts them behind the selection in a fresh list. The browser can keep playing the file it already has.

`neighbor` looks up the current entry each time. Pass `1` to look ahead and `-1` to look behind. A missing neighbor returns `nothing`. For this player, the end of the last song means stop.

## 02 / Catch two convincing mistakes

### 02.1 / Prove the quarter mark

Create **test.mamba** in the project root.

~~~mamba
grab assert from 'node:assert/strict'
grab {clock, seekTo, toFront, neighbor} from './src/queue.mamba'

assert.equal seekTo(25,180), 45
assert.equal clock(seekTo(50,180)), '1:30'
assert.equal clock(65.9), '1:05'
assert.equal clock(180), '3:00'
assert.equal seekTo(-10,180), 0
assert.equal seekTo(120,180), 180
assert.equal seekTo(25,NaN), 0
assert.equal clock(Infinity), '0:00'
present 'Quarter mark 0:45. Halfway 1:30.'
~~~

~~~bash
npm test
~~~

Look for **Quarter mark 0:45. Halfway 1:30.** Now temporarily replace `fraction * duration` with `fraction * 100` in `src/queue.mamba`. Save and run `npm test` again. Expect **25 !== 45**. You just told the player that every song lasts a hundred seconds. On a hundred-second song you might never spot that mistake.

Restore `fraction * duration`, save and rerun `npm test`. Get the passing line back before continuing.

### 02.2 / Give two songs the same name

Imagine two folders that both contain a file called `mix.wav`. Append to **test.mamba**.

~~~mamba
# Two separate selections can have the same filename.
a = {name: 'mix.wav'}
b = {name: 'mix.wav'}
pair = [a,b]
assert.equal neighbor(pair, a, 1), b
assert.equal neighbor(pair, a, -1), nothing
assert.equal neighbor(pair, b, 1), nothing
order = toFront pair, b
assert.equal order[0], b
assert.equal order[1], a
assert.equal pair[0], a
assert.equal neighbor(order, a, -1), b
assert.equal neighbor(order, a, 1), nothing
present 'Moving a song keeps both selections.'
~~~

~~~bash
npm test
~~~

Expect both lines.

~~~text
Quarter mark 0:45. Halfway 1:30.
Moving a song keeps both selections.
~~~

`a` and `b` have identical names. The assertions ask whether each row holds the exact object we expect. Try changing `item isnt entry` to `item.name isnt entry.name` in `toFront`. Run `npm test`. Both names match, so the filter throws away both entries before putting only `b` back. The check for `order[1]` fails. Restore `item isnt entry` and run `npm test` once more.

## 03 / Give the browser a turn

### 03.1 / Mount the player

Create **public/index.html**.

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Side A · Code Come Up</title>
  <link rel="icon" href="data:,">
  <link rel="stylesheet" href="./style.css">
  <script src="./player.js" defer></script>
</head>
<body>
  <div id="app"></div>
</body>
</html>
~~~

`defer` lets the page finish parsing before the script looks for the element with ID `app`. We’ll attach the Kofu component there. The browser already has an audio player built in. We’ll use it for decoding and playback and draw our own controls.

### 03.2 / Take files from two places

Create **src/player.mamba** with this first block. The test imports `queue.mamba` because it runs the source. In the browser build, the compiler puts `queue.js` beside `player.js` in `build`. That explains the different extension below.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, section, div, h1, h2, p, span, button, label, input} from '@codecomeup/kofu/view'
grab {clock, seekTo, toFront, neighbor} from './queue.js'

empty = ->
  tracks: []
  current: nothing
  elapsed: 0
  duration: 0
  playing: no
  status: 'No track selected'
  hint: ''

blueprint Deck inheritsFrom Komponent
  state: -> empty()

  add: (files) ->
    batch = []
    forEvery file in Array.from(files)
      if file.type.startsWith('audio/') or /\.(wav|mp3|ogg|m4a|flac)$/i.test(file.name)
        batch.push {file, name: file.name}
    hint = if batch.length is files.length then '' otherwise 'Skipped a file. Try WAV or MP3.'
    @setState {tracks: @state.tracks.concat(batch), hint}
    @select batch[0], no if batch.length and not @state.current

  pick: (event) =>
    @add event.target.files
    event.target.value = ''

  drop: (event) =>
    event.preventDefault()
    @add event.dataTransfer.files
~~~

Follow one file from the picker. `pick` hands the list to `add`. We wrap each file in an entry, append the batch and select the first new track only if nobody is already listening. Clearing the picker’s value lets you choose the same file again. Dropping files calls the same `add` method. The filename and type checks are a first pass. A file called `song.wav` may still contain something the browser can’t decode.

`@` refers to this instance of the player. `@state` holds what Kofu needs to draw, and `@setState` updates the fields we supply. The `=>` on `pick` and `drop` keeps the player available as `@` when the browser calls those handlers.

### 03.3 / Give a file a temporary address

Append to **src/player.mamba**. Keep the two leading spaces before each method. You’re still inside `Deck`.

~~~mamba
  # Release the old source before attaching a new one.
  release: ->
    old = @audio
    return unless old
    @audio = nothing
    old.pause()
    old.removeAttribute 'src'
    old.load()
    URL.revokeObjectURL @url

  komponentWillUnmount: -> @release()

  clear: ->
    @release()
    @setState empty()
~~~

The browser can give a local file a temporary address called a **blob URL**. We only need one at a time. Before changing songs, detach the old audio player, stop it, release its source and [revoke the address](https://developer.mozilla.org/en-US/docs/Web/API/URL/revokeObjectURL_static). We leave the actual files on disk alone.

Why assign `nothing` to `@audio` first? The previous song might still send a final event while we’re starting the next one. We need a way to tell which player sent it.

### 03.4 / Listen to the right song

Append this block to **src/player.mamba**.

~~~mamba
  select: (entry, autoplay) ->
    return unless entry
    @release()
    audio = make Audio()
    @audio = audio
    @url = URL.createObjectURL entry.file
    @setState {current: entry, elapsed: 0, duration: 0, playing: no, status: 'Loading'}
    audio.onloadedmetadata = =>
      return unless audio is @audio
      status = if audio.paused then 'Ready' otherwise 'Playing'
      @setState {duration: audio.duration, status}
    audio.ontimeupdate = =>
      @setState {elapsed: audio.currentTime} if audio is @audio
    audio.onplaying = =>
      @setState {playing: yes, status: 'Playing'} if audio is @audio
    audio.onpause = =>
      @setState {playing: no, status: 'Paused'} if audio is @audio
    audio.onended = =>
      return unless audio is @audio
      upcoming = neighbor @state.tracks, @state.current, 1
      if upcoming
        @select upcoming, yes
      otherwise
        @setState {playing: no, status: 'Queue finished'}
    audio.onerror = =>
      @setState {playing: no, status: 'Cannot play this file'} if audio is @audio
    audio.src = @url
    @play() if autoplay
~~~

![After Next, a pause event from the old track is ignored. Only the new player sets the screen to Playing.](images/events.svg)

Put a finger on `audio`, the player this particular call created. Put another on `@audio`, the player currently in charge. After a skip those fingers can point to two different players. When they disagree, ignore the old event.

| Event | What to show or do |
| --- | --- |
| `loadedmetadata` | Display the length once the browser has read it. |
| `timeupdate` | Read the playback position and move the clock. |
| `playing` and `pause` | Change the button to match playback. |
| `ended` | Start the next entry if one exists. Otherwise show Queue finished. |
| `error` | Keep the queue and tell the listener this file won’t play. |

The browser controls the cadence of [timeupdate](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/timeupdate_event). Adding a second every time it fires would make the clock race. Read `audio.currentTime` instead.

### 03.5 / Ask for playback and handle a refusal

Append to **src/player.mamba**.

~~~mamba
  # Ask the media element to play. It can say no.
  play: ->
    audio = @audio
    attempt
      waitForIt audio.play()
    onFail issue
      return unless audio is @audio
      return if issue.name is 'AbortError'
      status = if issue.name is 'NotAllowedError' then 'Press Play to start' otherwise 'Cannot play this file'
      @setState {playing: no, status}

  toggle: ->
    return unless @audio
    if @audio.paused then @play() otherwise @audio.pause()

  seek: (event) =>
    seconds = seekTo Number(event.target.value), @state.duration
    @audio.currentTime = seconds
    @setState {elapsed: seconds}

  skip: (step) ->
    @select neighbor(@state.tracks, @state.current, step), yes
~~~

[Playing audio](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/play) is a request that can fail. `waitForIt` waits for the result. If browser policy blocks playback, we invite a deliberate press of Play. If you switch songs while the previous one is starting, an abandoned request should never put an error over the new title.

The slider gives us text. `Number` turns it into a percentage we can calculate with. Setting [currentTime](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/currentTime) asks the browser to seek in seconds. Updating the screen right away gives the listener feedback even while paused.

### 03.6 / Draw the queue and the controls

Append to **src/player.mamba**.

~~~mamba
  # Each row remembers its own selection.
  row: (entry, index) ->
    selected = entry is @state.current
    style = if selected then 'row active' otherwise 'row'
    div {className: style}, =>
      span String(index+1).padStart(2,'0')
      button '.song', {onclick: => @select entry, yes}, entry.name
      if index > 0
        button '.move', {onclick: => @setState {tracks: toFront(@state.tracks, entry)}}, 'Move first'

  controls: ->
    state = @state
    ready = Number.isFinite(state.duration) and state.duration > 0
    percent = if ready then 100 * state.elapsed / state.duration otherwise 0
    before = neighbor state.tracks, state.current, -1
    after = neighbor state.tracks, state.current, 1
    input {type: 'range', min: 0, max: 100, step: 1, value: String(percent), disabled: not ready, 'aria-label': 'Seek', 'aria-valuetext': clock(state.elapsed), oninput: @seek}
    div '.times', =>
      span clock(state.elapsed)
      span clock(state.duration)
    div '.controls', =>
      button {disabled: not before, onclick: => @skip -1}, 'Previous'
      button '.play', {disabled: not state.current, onclick: => @toggle()}, (if state.playing then 'Pause' otherwise 'Play')
      button {disabled: not after, onclick: => @skip 1}, 'Next'
~~~

Here’s the trip back from seconds to a percentage. Divide the elapsed time by the total duration and multiply by 100. At 45 seconds that puts the handle at 25%. We chose whole percentage points, so on a three-minute track one keyboard step represents 1.8 seconds. The clock still reads the actual elapsed time.

Look at the two different actions in `row`. Clicking a title deliberately starts that track from the beginning. **Move first** only changes the list. That’s how we keep listening through a reorder.

### 03.7 / Bring it all together

Append the final block to **src/player.mamba**. The last `mount` starts at the left margin.

~~~mamba
  # Render the deck and the queue.
  present: ->
    state = @state
    title = state.current?.name or 'Choose a track'
    main {ondragover: (event) -> event.preventDefault(), ondrop: @drop}, =>
      header =>
        h1 'Side A'
        span 'CODE COME UP   /   07'
      section '.deck', =>
        div {className: if state.playing then 'sleeve live' otherwise 'sleeve', 'aria-hidden': 'true'}, =>
          div '.disc', ''
          span 'A'
        div '.panel', =>
          p {role: 'status'}, state.status
          h2 title
          @controls()
      label '.files', =>
        span '+  Add tracks or drop audio here'
        input {type: 'file', accept: 'audio/*', multiple: yes, onchange: @pick, 'aria-label': 'Add tracks'}
      p {role: 'alert'}, state.hint if state.hint
      div '.line', =>
        h2 "Queue  /  #{state.tracks.length}"
        button '.clear', {disabled: not state.tracks.length, onclick: => @clear()}, 'Clear queue'
      forEvery entry, index in state.tracks
        @row entry, index
      p '.foot', 'Files stay on this device. Refreshing clears the queue.'

mount Deck, document.querySelector('#app')
~~~

`present` reads the player state and describes the screen. The label holds a real file input, and the drop handler covers the player. We don’t request a song from a server or upload the listener’s selections. Reloading clears the list. There’s no shared account or database in this build.

### 03.8 / Make a record sleeve

Create **public/style.css**. The concentric grooves are gradients. The record starts turning when playback begins and stays still if the device requests reduced motion.

~~~css
* { box-sizing: border-box }
:root { --ink: #192e38; --paper: #fff8e8; --hot: #ff6543; --line: #b6b5a5 }
body {
  margin: 0; color: var(--ink); background: #ede7d5;
  font: 16px system-ui, sans-serif;
}
main { width: min(92%, 820px); margin: 4vh auto; padding-bottom: 18px }
header, .line, .times { display: flex; justify-content: space-between; align-items: center }
header { border-bottom: 3px solid; margin-bottom: 18px; padding-bottom: 10px }
h1, h2, p { margin: 0 }
h1 { font: italic bold 52px Georgia, serif; letter-spacing: -.05em }
header span, .line h2, .times, .row span, [role=status] {
  font: 700 14px ui-monospace, monospace; letter-spacing: .06em;
}
.deck {
  display: grid; grid-template-columns: 32% minmax(0, 1fr); align-items: center;
  background: var(--ink); color: var(--paper); border-radius: 18px; padding: 24px; gap: 30px;
}
.sleeve {
  display: grid; place-items: center; position: relative; aspect-ratio: 1; overflow: hidden;
  background: repeating-linear-gradient(135deg, #ff6543 0 10%, #ffbb56 10% 15%, #ffdf94 15% 20%, #4aa499 20% 30%);
  border-radius: 7px;
}
.sleeve span { font: italic bold 2rem Georgia; position: absolute; color: var(--ink) }
.disc {
  width: 86%; aspect-ratio: 1; border-radius: 50%; box-shadow: 4px 6px 10px #18232766;
  background: radial-gradient(circle, #ffca64 0 25%, transparent 26%),
    conic-gradient(#0000, #fff3, #0000 28%, #0000 53%, #fff3, #0000 82%),
    repeating-radial-gradient(#101822 0 3px, #263746 3px 4px);
}
@keyframes spin { to { transform: rotate(360deg) } }
@media (prefers-reduced-motion: no-preference) { .live .disc { animation: spin 3s linear infinite } }
[role=status] { color: #ffca64; text-transform: uppercase }
.panel h2 { font-size: clamp(21px, 4vw, 28px); margin: 8px 0 14px; overflow-wrap: anywhere }
input[type=range] { accent-color: var(--hot); width: 100%; margin: 0; height: 30px; cursor: pointer }
.times { color: #d8e3de }
.controls { display: flex; gap: 9px; margin-top: 18px }
button {
  min-height: 44px; cursor: pointer; color: inherit; border: 0; background: transparent;
  font: 700 15px system-ui; padding: 0 8px;
}
.controls button { flex: 1; border: 1px solid #9babae; border-radius: 40px }
.controls .play { background: #ffca64; color: var(--ink); border: 0 }
button:disabled { opacity: .52; cursor: default }
button:enabled:hover { text-decoration: underline }
button:focus-visible, .files:focus-within { outline: 3px solid #e35827; outline-offset: 3px }
.files {
  display: block; position: relative; text-align: center; font-weight: bold; padding: 16px 6px;
  border: 2px dashed #627d7a; border-radius: 12px; background: var(--paper); margin: 16px 0;
}
.files input { position: absolute; inset: 0; width: 100%; height: 100%; opacity: 0; cursor: pointer }
[role=alert] { color: #992c16; font-weight: 600 }
.line { border-bottom: 2px solid }
.row {
  display: grid; grid-template-columns: 32px 1fr auto; padding: 6px 8px;
  align-items: center; border-bottom: 1px solid var(--line);
}
.row.active { background: #ffdf9e; box-shadow: inset 4px 0 var(--hot) }
.row span { text-align: center }
.song { text-align: left; overflow-wrap: anywhere }
.move, .clear { text-decoration: underline; font-size: 14px }
.foot { text-align: center; margin-top: 20px; font-size: 14px }
@media (max-width: 620px) {
  main { margin: 14px auto }
  h1 { font-size: 38px }
  .deck { grid-template-columns: 100%; padding: 16px; gap: 12px }
  .sleeve { width: 100%; aspect-ratio: auto; height: 112px }
  .disc { width: 104px }
  .sleeve span { font-size: 20px }
  .panel h2 { margin-bottom: 4px }
  .controls { gap: 5px; margin-top: 12px }
  .controls button, .files { font-size: 14px }
  .row { padding-inline: 4px; grid-template-columns: 26px 1fr auto }
  .song, .move { font-size: 13px; padding: 4px }
}
~~~

### 03.9 / Run the player

From **side-a**, run this block.

~~~bash
npm test && npm run build && npm start
~~~

Look for both passing lines, two compiled files, the bundled `public/player.js` and the local address. Open [127.0.0.1:4405](http://127.0.0.1:4405/). Keep this terminal running. After changes to MambaScript, run `npm run build` from a second terminal in the project root and refresh.

![The empty player shows Choose a track, an empty queue and disabled playback controls.](images/empty.png)

If the page is blank, check that `public/player.js` exists and look for errors in the browser console. If the page appears without the sleeve, check that `style.css` is under `public` alongside the HTML.

## 04 / Try the proof

### 04.1 / Line up two songs

Choose **Add tracks** and pick **Late Checkout.wav**. Wait for **Ready**. Drag **Window Seat.wav** from your file manager onto the player, or choose it with **Add tracks**. Adding one at a time makes the order predictable. Leave Play alone for the moment.

![Late Checkout is selected, Window Seat is second and the duration reads 3:00.](images/loaded.png)

You should see two entries. Previous is disabled because we’re already at the first song. If the short track is first, press **Clear queue** and add the tracks again in the order above.

### 04.2 / Land at exactly 45 seconds

Drag the handle a quarter of the way across. On a desktop, leave the slider focused and nudge it with the left or right arrow until the clock reads **0:45**. If the clock is unclear, press Home on the focused slider, then press Right 25 times. Each step adds one percentage point. The status still says **Ready** because we haven’t started playback yet.

Slide to the midpoint. What should the clock say before you press Play?

![The playhead is centered with 1:30 elapsed and 3:00 total.](images/half.png)


Prove the diagram from 01.2. Click **Move first** beside Window Seat. Late Checkout should stay highlighted in row 02 at 1:30. Now click **Move first** beside Late Checkout to return it to row 01.

Press **Play**. Look for **Playing** and a clock advancing from 1:30. Press **Pause**. Wait two seconds. The clock should hold. Drag back toward the start and press Play again to hear the change.

### 04.3 / Change the order while listening

With Late Checkout selected, press **Next** once. Watch for Window Seat and **0:24**. If you already switched songs during the last exercise, you’re in the right place. Pause, drag to the middle and check for **0:12**. Click **Move first** next to Window Seat. Watch the highlight move up with the song. The clock should still read 0:12.

![Window Seat has moved to row one and remains selected. The recording is paused halfway through the short track.](images/moved.png)

For a second run, keep Window Seat paused. Click **Move first** beside Late Checkout so Window Seat is second again. Press **Play**, then **Move first** beside Window Seat while it plays. Watch 0:12 become 0:13 without restarting. Listen for an uninterrupted beat. Press **Next** to return to Late Checkout. **Previous** should now lead back to Window Seat. Try the same sequence with a phone-sized browser and the file picker.

### 04.4 / Let the song finish

With Window Seat first in the queue, click its title to start it. Seek close to the end. Leave a little music to play. When the track ends, Late Checkout should start. Jump near the end again. When that final song ends, watch for **Queue finished**. Press **Play** to hear it again.

If the browser asks for another gesture, press **Play**. If you hear nothing while the timer advances, check the tab’s mute setting and the selected audio output.

### 04.5 / Try to fool the player

Keep the server running. In a second Bash terminal, create a throwaway text file with an audio extension. The command prints its location.

~~~bash
samples=$(mktemp -d) &&
printf 'This is text.' > "$samples/bad.wav" &&
echo "$samples/bad.wav"
~~~

Clear the queue and choose `bad.wav` from that directory. It has the right name and the wrong contents.

![A file called bad.wav triggers Cannot play this file. The queue and Clear queue remain available.](images/error.png)

Add a real WAV, then click its title. Music should play again. Next, add that same WAV a second time. Check that both rows remain when you move the last entry to the top. Refresh and confirm the queue is empty.

**Optional close-up.** Copy each practice WAV into a different empty folder. Name each copy `mix.wav`. Add the long one first and the short one second. Seek to 1:30 on the long song, then move the short one first. Both titles match. The highlight in row 02 and the 3:00 duration tell you which recording is selected.

## 05 / Ship Side A

### 05.1 / Rehearse from a clean directory

Stop the local server with **Ctrl+C**. Save all files. From the project root, run this block in Bash. It copies only the three files your browser needs to a new, temporary folder and starts a second server there.

~~~bash
npm test && npm run build &&
preview=$(mktemp -d) &&
cp public/index.html public/style.css public/player.js "$preview/" &&
ls -1 "$preview" &&
python3 -m http.server 4406 --bind 127.0.0.1 --directory "$preview"
~~~

Visit [127.0.0.1:4406](http://127.0.0.1:4406/) and load both tracks from your computer. Seek to 0:45, press Play and skip to Window Seat. Confirm the preview plays both even though the WAVs are outside the served folder. Stop with **Ctrl+C**.

### 05.2 / Put it on a server

For a public URL, use a **new hostname** you control, pointed at a Linux VM with SSH access, sudo, Nginx, Certbot and its Nginx plugin already set up. Allow HTTP and HTTPS to reach that VM. If you already have a static host, upload the same three files together to its document root and skip to the next check.

On your **computer**, replace the two example values below. Use a host without an existing player directory or site configuration. Keep credentials private.

~~~bash
remote='your-user@your-server'
site='player.example.com'
ssh "$remote" "mkdir player-upload" &&
scp public/index.html public/style.css public/player.js "$remote:player-upload/" &&
ssh -t "$remote" "sudo mkdir /var/www/$site && sudo install -m 644 player-upload/* /var/www/$site/"
~~~

If either directory exists, stop and inspect it. The commands assume a fresh destination. Now connect to the VM.

~~~bash
ssh "$remote"
~~~

On the **VM**, enter the same real hostname again. These commands assume the Debian or Ubuntu Nginx layout with `sites-enabled` included. This block listens for IPv4 traffic. If your hostname also has an AAAA record pointing here, add `listen [::]:80;` directly below `listen 80;` on an IPv6-enabled host. The backslashes preserve the Nginx variables when Bash writes the file.

~~~bash
site='player.example.com'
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

Wait for a successful configuration test and reload. Verify that the HTTP page shows **Side A** before requesting HTTPS. Complete the Certbot prompts privately.

~~~bash
page=$(curl -fsS "http://$site/") &&
grep -F '<title>Side A · Code Come Up</title>' <<<"$page" &&
sudo certbot --nginx -d "$site"
~~~

### 05.3 / Check the URL a viewer will use

From any Bash terminal with curl, set `site` to the actual hostname serving your files. This works for the VM and for a static host serving from the site root. If you used a subfolder, include it after the hostname. Leave off the trailing slash.

~~~bash
site='player.example.com'
curl -fsSI "https://$site/"
curl -fsSI "https://$site/style.css"
curl -fsSI "https://$site/player.js"
~~~

Check for successful responses. Open the public URL and select a file on that device. Confirm that you can play, pause and seek. A fresh visit starts empty. Each visitor chooses their own files.

If a static host returns a blank app, inspect the response for `player.js`. Some hosts serve the home page when a file is missing. A 200 response containing HTML can still leave the player blank.

## 06 / Leave them with a challenge

The next time you try to hear one drum hit, a step of 1.8 seconds may be too big. In **src/player.mamba**, change `step: 1` to `step: 0.1` on the range input. What happens to the duration of one Right press on a three-minute song?

~~~bash
npm test && npm run build && npm start
~~~

Reload the local player and choose Late Checkout again. With the slider focused, press Home and then Right six times. You’ve moved 0.6% of 180 seconds. The clock should show **0:01** because 1.08 seconds have passed on the scale. Before the change, those same presses covered 10.8 seconds. What do we gain in precision and lose in speed?

Stop the server with Ctrl+C. Restore `step: 1`, run `npm test && npm run build` and restart with `npm start` if you want another take. Keep the original version at one percentage point per press.

For more practice, use the [MambaScript language reference](https://mambascript.org/docs/reference/) to trace the array operations in `toFront`. Read [Kofu components](https://kofu.codecomeup.com/docs/components/) and [events](https://kofu.codecomeup.com/docs/events/). Trace a click on **Next** all the way to the next song’s first clock update.
