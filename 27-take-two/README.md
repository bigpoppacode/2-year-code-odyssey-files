# Take Two

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 27 · Build a Screen Recorder in MambaScript**

**What happens when I press Stop sharing in the browser?**

Your cursor is still in the browser toolbar when you end the share. The Stop button inside our app never gets clicked. Where should we put the code that makes the last frame playable?

![Take Two in the browser](images/open.png)

## 01 / Set up the workshop

Choose a browser tab or window, record a short demo, preview the result and download the video.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4627/](http://127.0.0.1:4627/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Separate the closing signal from the file

Stopping the recorder queues the remaining data. Wait for its stop event before building the file. Ignore empty chunks. An empty recording deserves a clear retry.

Create **src/rules.mamba**.

~~~mamba
finish = (chunks) ->
  parts = chunks.filter (piece) -> piece.size > 0
  panic make Error 'Empty take. Record a few seconds and try again.' unless parts.length
  make Blob parts, {type:'video/webm'}

explain = (name) ->
  if name in ['NotAllowedError','AbortError']
    return 'Sharing canceled or blocked. Try again when ready.'
  'Capture unavailable. Use desktop Chromium and allow tab sharing.'

share {finish, explain}
~~~

## 03 / Make the last chunk count

Use pieces of plain text as stand-ins. This test checks ordering and byte preservation. Only playback can tell us the browser produced a working WebM.

Replace the contents of **test.mamba**.

~~~mamba
grab assert from 'node:assert/strict'
grab {finish, explain} from './src/rules.mamba'

clip = finish [make Blob(['one']),make Blob([]),make Blob(['two'])]
assert.equal clip.type, 'video/webm'
assert.equal (waitForIt clip.text()), 'onetwo'
assert.throws (-> finish [])
assert.match explain('NotAllowedError'), /Try again/
present 'The last chunk survived.'
~~~

Run `npm test`. Expect **The last chunk survived.** The test joins two tiny pieces into one file. You still need to try both ways of ending a capture in the browser. A test that only joins bytes cannot tell you whether a browser event reached the right handler.

## 04 / Protect the chooser

The click must lead straight to the browser’s capture prompt. Lock the controls during selection and refuse audio. Keep the preview outside Kofu in the supplied HTML so a repaint can’t replace the player. The source is an object URL created by this page.

Replace the contents of **src/app.mamba**.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {section, p, div, button, a} from '@codecomeup/kofu/view'
grab {finish, explain} from './rules.js'

player = document.querySelector 'video'
release = (stream) -> stream?.getTracks().forEach (track) -> track.stop()

blueprint Studio inheritsFrom Komponent
  state: -> {phase:'idle', note:'Choose only the practice tab.', ready:no}

  stop: =>
    if @recorder?.state is 'recording'
      @setState {phase:'saving', note:'Finishing the take…'}
      @recorder.stop()

  start: =>
    @setState {phase:'choosing', note:'Waiting for your choice…'}
    stream = nothing
    attempt
      stream = waitForIt navigator.mediaDevices.getDisplayMedia {video:yes, audio:no}
      @record stream
    onFail issue
      release stream
      @setState {phase:'idle', note:explain(issue.name)}
~~~

## 05 / Listen on both sides

A browser stop ends the video track. A button click calls stop directly. If recording has already ended, the state guard leaves the pending stop event alone. Both paths release the tracks and preserve the old preview until the new file is ready.

Append to **src/app.mamba**.

~~~mamba
  record: (stream) ->
    chunks = []
    rec = make MediaRecorder stream, {mimeType:'video/webm'}
    @recorder = rec
    stream.getVideoTracks()[0].onended = @stop
    rec.ondataavailable = (event) -> chunks.push event.data
    rec.onerror = -> chunks.length = 0
    rec.onstop = =>
      release stream
      attempt
        file = finish chunks
        if @url
          URL.revokeObjectURL @url
        @url = URL.createObjectURL file
        player.src = @url
        player.hidden = no
        @setState {phase:'idle', ready:yes, note:"Take ready · #{file.size} bytes"}
      onFail issue
        @setState {phase:'idle', note:issue.message}
    rec.start()
    @setState {phase:'recording', note:'Recording · Stop here or in the browser.'}
~~~

## 06 / Hand off a local file

The download anchor exists just for this click. Use only the URL you generated above. The video retains that URL until replacement or navigation. The next take starts with an empty chunk list.

Append to **src/app.mamba**.

~~~mamba
  download: =>
    link = document.createElement 'a'
    link.href = @url
    link.download = 'practice.webm'
    link.click()

  present: ->
    section =>
      a {href:'./practice.html', target:'_blank', rel:'noopener'}, 'Practice tab'
      p '.highlight', {role:'status'}, @state.note
      div '.buttons', =>
        button {onclick:@start, disabled:@state.phase isnt 'idle'}, 'Record tab or window'
        button {onclick:@stop, disabled:@state.phase isnt 'recording'}, 'Stop'
        button '.light', {onclick:@download, disabled:not @state.ready}, 'Download WebM'

mount Studio, document.querySelector('#app')
~~~

## 07 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4627/](http://127.0.0.1:4627/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Share a test tab, stop from the browser control and play the downloaded clip.

1. Use desktop Chromium with tab capture and WebM recording. Open **Practice tab** in its own tab. Back here choose **Record tab or window**. Share only the practice tab. Never capture a personal window, an entire desktop or somebody else’s work.
2. Change the practice tab’s number a few times. End the share with the **browser’s Stop sharing control**. Return here, wait for “Take ready” and play the preview.
3. Press **Download WebM**. Open the saved local file in Chromium and check the last number. Repeat with the app’s own Stop button and compare the two paths. Our screenshot demonstrates a test clip. The browser toolbar itself is outside the page.

![Take Two after the demonstration](images/proof.png)

## 08 / Take another pass

**Handle a canceled permission prompt.**

Cancel the chooser once. The catch branch releases any tracks already acquired and sends the exception name to `explain`. Both cancellation and a denied grant may surface as NotAllowedError. Offer the same retry for both. Try again and confirm that Record is enabled and your previous successful clip still plays.

## 09 / Reset and rehearse the release

Stop capture, reload to drop the temporary URL and close the practice tab. Keep the downloaded file only if you want a sample for the video library.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4627/](http://127.0.0.1:4627/) in a fresh browser context and repeat the proof. The deployable files are public/index.html, public/style.css and public/app.js. The local server serves exactly that directory. Keep the relative paths intact. Finish with **Ctrl+C**. Nothing needs to leave loopback.
