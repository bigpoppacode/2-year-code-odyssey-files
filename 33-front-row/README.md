# Front Row

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 33 · Build an Event Ticketing App in MambaScript**

**Can you use a screenshot of a ticket twice?**

Imagine two friends arriving at opposite doors with the same screenshot. Both images look perfect. Which piece of information can change after the first friend walks in? Keep the image fixed and put that one fact on the server.

![Front Row in the browser](images/open.png)

## 01 / Set up the workshop

Reserve a seat and issue a QR ticket. Scan it at the door and see what happens when someone presents it a second time.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4633/](http://127.0.0.1:4633/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Read the supplied `app.mamba`. Wardell runs on loopback and mounts the routes you register under `/api`. Each process starts empty. Keep one process running during the demonstration and use separate browser contexts for different people. Never expose this practice server to the public. It assumes trusted local participants and has no durable database.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Separate a seat from a ticket

The seating chart is public. A ticket also carries a random secret that the chart never reveals. Store one secret per reserved seat and index the admission record by it. Nothing between checking availability and saving the reservation waits for another task.

Replace the contents of **actions.mamba**.

~~~mamba
grab {randomBytes} from 'node:crypto'
grab {problem} from '@codecomeup/wardell'

token = -> randomBytes(16).toString 'hex'

install = (api, now) ->
  seats = ['A1','A2','A3','B1','B2','B3']
  reserved = make Set()
  passes = make Map()
  api.get '/seats', ->
    {open:seats.filter (seat) -> not reserved.has seat}

  api.post '/reserve/:seat', (ctx) ->
    seat = ctx.params.seat
    panic problem 400, 'Unknown seat.' unless seats.includes seat
    panic problem 409, 'Already reserved. Refresh the chart.' if reserved.has seat
    code = token()
    reserved.add seat
    passes.set code, {seat, first:nothing}
    {seat, code}
~~~

## 03 / Write the first time once

A repeat gets the original stored timestamp. Compare this with a tempting shortcut that computes the current time for every response. That version would quietly erase the evidence you came for.

Append to **actions.mamba**.

~~~mamba
  api.post '/scan', (ctx) ->
    record = passes.get ctx.request.body?.code
    panic problem 404, 'Unknown ticket.' unless record
    admitted = record.first is nothing
    record.first = now() if admitted
    {admitted, seat:record.seat, first:record.first}

share install
~~~

## 04 / Open both doors

Try to reserve the seat twice. Then send two scans concurrently. Check the number of admissions across both results, since the server can receive them in either order.

Replace the contents of **test.mamba**.

~~~mamba
grab assert from 'node:assert/strict'
grab createApp from './app.mamba'

clock = {ms:1000}
app = createApp {port:0}, (-> clock.ms)
attempt
  address = waitForIt app.start()
  root = "http://127.0.0.1:#{address.port}/api/"
  send = (path, data, status = 200, headers = {}) ->
    options = {headers}
    if data
      options.method = 'POST'
      if Buffer.isBuffer data
        headers['Content-Type'] = 'application/octet-stream'
        options.body = data
      otherwise
        headers['Content-Type'] = 'application/json'
        options.body = JSON.stringify data
    response = waitForIt fetch root + path, options
    result = waitForIt response.json()
    assert.equal response.status, status, "#{path} returned #{response.status}"
    result

  pass = waitForIt send 'reserve/A3', {}
  waitForIt send 'reserve/A3', {}, 409
  waitForIt send 'scan', {code:'A3'}, 404
  data = {code:pass.code}
  pair = waitForIt Promise.all [send('scan', data), send('scan', data)]
  accepted = pair.filter (result) -> result.admitted
  assert.equal accepted.length, 1
  assert.equal pair[0].first, pair[1].first
  clock.ms = 8000
  again = waitForIt send 'scan', data
  assert.equal again.admitted, no
  assert.equal again.first, 1000
  present 'Two doors, one admission.'
regardless
  waitForIt app.stop()
~~~

Run `npm test`. Expect **Two doors, one admission.** The same first admission time should come back to both scanners. If both say yes, inspect the gap between reading the seat and recording entry.

## 05 / Turn pixels back into a code

Use qrcode for drawing and jsqr for reading. The scanner decodes a local PNG, paints it into a temporary canvas and reads its pixel buffer. The server only receives the decoded practice token. Reject oversized files and unexpected payloads before sending anything.

Replace the contents of **src/app.mamba**.

~~~mamba
grab QRCode from 'qrcode'
grab jsQR from 'jsqr'
grab {Komponent, mount} from '@codecomeup/kofu'
grab {section, div, span, strong, h2, p, a, form, label, input, button, img} from '@codecomeup/kofu/view'

request = (path, data, headers = {}) ->
  options = {headers}
  if data
    options.method = 'POST'
    if data instanceof File
      headers['Content-Type'] = 'application/octet-stream'
      options.body = data
    otherwise
      headers['Content-Type'] = 'application/json'
      options.body = JSON.stringify data
  response = waitForIt fetch "/api/#{path}", options
  result = waitForIt response.json()
  panic make Error(result.msg or 'Request failed.') unless response.ok
  result

decode = (file) ->
  if file.size > 2000000 or file.type isnt 'image/png'
    panic make Error 'Choose a PNG under 2 MB.'
  picture = waitForIt createImageBitmap file
  canvas = document.createElement 'canvas'
  canvas.width = picture.width
  canvas.height = picture.height
  brush = canvas.getContext '2d'
  brush.drawImage picture, 0, 0
  picture.close()
  pixels = brush.getImageData 0, 0, canvas.width, canvas.height
  found = jsQR pixels.data, canvas.width, canvas.height
  unless found and /^[0-9a-f]{32}$/.test(found.data)
    panic make Error 'No practice QR found. Include the white margin.'
  found.data
~~~

## 06 / Issue the image

The PNG is a visual encoding of the random ticket secret. Offer a download through a temporary anchor created from the generated image. Keep every seat button disabled while a reservation is being processed.

Append to **src/app.mamba**.

~~~mamba
blueprint Theater inheritsFrom Komponent
  state: -> {open:[], image:'', seat:'', note:'Pick a seat or scan a ticket.', busy:no}

  refresh: =>
    attempt
      chart = waitForIt request 'seats'
      @setState {open:chart.open}
    onFail issue
      @setState {note:issue.message}

  komponentDidMount: -> @refresh()

  reserve: (seat) ->
    @setState {busy:yes}
    attempt
      pass = waitForIt request "reserve/#{seat}", {}
      image = waitForIt QRCode.toDataURL pass.code, {width:250, margin:4}
      @setState {image, seat, note:"Reserved #{seat}. Save your ticket now."}
    onFail issue
      @setState {note:issue.message}
    regardless
      @setState {busy:no}
      @refresh()

  download: =>
    link = document.createElement 'a'
    link.href = @state.image
    link.download = "ticket-#{@state.seat}.png"
    link.click()
~~~

## 07 / Let the same file trigger another scan

Clear the file control after reading its first File. That small step lets an unchanged filename fire another change event. The timestamp in the result comes from the admission record.

Append to **src/app.mamba**.

~~~mamba
  scan: (event) =>
    file = event.target.files[0]
    return unless file
    event.target.value = ''
    @setState {busy:yes, note:'Reading QR…'}
    attempt
      code = waitForIt decode file
      result = waitForIt request 'scan', {code}
      verdict = if result.admitted then 'Admitted' otherwise 'Already used'
      stamp = make Date(result.first).toISOString()
      @setState {note:"#{verdict} · #{result.seat} · First admission #{stamp}"}
    onFail issue
      @setState {note:issue.message}
    regardless
      @setState {busy:no}
      @refresh()

  present: ->
    section =>
      p '.highlight', {role:'status'}, @state.note
      div '.row', =>
        h2 'Open seats'
        button '.light', {onclick:@refresh}, 'Refresh'
      div '.buttons', =>
        @state.open.forEach (seat) =>
          button {disabled:@state.busy, onclick: => @reserve seat}, seat
        p 'Sold out' unless @state.open.length
      if @state.image
        img {src:@state.image, alt:"Ticket for #{@state.seat}"}
        button {onclick:@download}, 'Save ticket PNG'
      label '.card', =>
        span 'Scan ticket · PNG'
        input {type:'file', accept:'image/png', disabled:@state.busy, onchange:@scan}

mount Theater, document.querySelector('#app')
~~~

## 08 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4633/](http://127.0.0.1:4633/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Scan a practice ticket twice. The second scan should show the first admission.

1. Press **A3** and wait for the QR image. Choose **Save ticket PNG**. Keep this browser open. The six seats belong to one fictional performance.
2. In a second browser profile on the same machine, open this page. Under **Scan ticket**, choose that PNG. Read the seat and the first admission time. This is an image scanner. It doesn’t need a webcam.
3. Select the same PNG again. Compare the first admission time digit by digit. A screenshot containing the complete QR and white margin should work too. Anyone with the image can claim the first entry.

![Front Row after the demonstration](images/proof.png)


## 09 / Take another pass

**Try two scanners at once.**

Make a fresh B1 reservation. Open the file picker in two scanner windows. Choose the same PNG in quick succession. One window should admit and the other should report that admission. The automated test sends both requests together with Promise.all. Inside one server process, lookup, check and assignment run without yielding. Multiple processes would require a shared database with an atomic conditional update.

## 10 / Reset and rehearse the release

Restart Wardell and refresh all the doors. Old QR images can no longer claim a seat, even if the new show issues the same seat number. Remove the disposable ticket downloads.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4633/](http://127.0.0.1:4633/) in a fresh browser context and repeat the proof. This is a Node deployment rehearsal. Keep app.mamba, actions.mamba, the built public folder and installed dependencies together. Restarting clears the server records. Finish with **Ctrl+C**. Nothing needs to leave loopback.
