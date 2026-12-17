# Short Lease

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 29 · Build a File Sharing App in MambaScript**

**Can a link stop working after I send it?**

Pass a note across a table. You can shut the drawer it came from. Can you make the copy in someone’s hand disappear? Build a link whose owner can answer the first question and whose recipient can answer the second.

![Short Lease in the browser](images/open.png)

## 01 / Set up the workshop

Upload a file and send someone a download link. Set an expiration time or turn the link off yourself.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4629/](http://127.0.0.1:4629/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Read the supplied `app.mamba`. Wardell runs on loopback and mounts the routes you register under `/api`. Each process starts empty. Keep one process running during the demonstration and use separate browser contexts for different people. Never expose this practice server to the public. It assumes trusted local participants and has no durable database.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Give out two different keys

Use one random ID in the download address and a separate owner secret for revocation. The supplied server middleware reads only binary uploads and caps them at one MiB. Keep names out of the filesystem. We will send every file as an attachment under a constant name.

Replace the contents of **actions.mamba**.

~~~mamba
grab {randomBytes} from 'node:crypto'
grab {problem} from '@codecomeup/wardell'

token = -> randomBytes(16).toString 'hex'

install = (api, now) ->
  links = make Map()
  api.post '/files/:seconds', (ctx) ->
    seconds = Number ctx.params.seconds
    bytes = ctx.request.body
    unless Number.isInteger(seconds) and 5 <= seconds <= 600
      panic problem 400, 'Choose 5–600 whole seconds.'
    unless Buffer.isBuffer(bytes) and bytes.length > 0
      panic problem 400, 'Choose a nonempty file.'
    panic problem 409, 'Restart the workshop to free space.' if links.size >= 24
    id = token()
    owner = token()
    untilMs = now() + seconds * 1000
    links.set id, {bytes, owner, untilMs, revoked:no}
    {id, owner, untilMs}
~~~

## 03 / Check every new request

Continue inside install. The server tests its own clock for each request, even when the user still has the old page open. A revoked record keeps a reason but releases the original bytes. The supplied Cache-Control header asks the browser to fetch a fresh decision.

Append to **actions.mamba**.

~~~mamba
  api.post '/revoke/:id', (ctx) ->
    row = links.get ctx.params.id
    unless row and row.owner is ctx.request.body?.owner
      panic problem 403, 'Only the owner can revoke.'
    row.revoked = yes
    row.bytes = nothing
    {revoked:yes}

  api.get '/download/:id', (ctx) ->
    row = links.get ctx.params.id
    panic problem 404, 'Unknown link.' unless row
    panic problem 410, 'Link revoked. Contact the sender.' if row.revoked
    if now() >= row.untilMs
      row.bytes = nothing
      panic problem 410, 'Link expired. Ask for a new link.'
    ctx.response.set 'X-Content-Type-Options', 'nosniff'
    ctx.response.attachment('practice.bin').send row.bytes

share install
~~~

## 04 / Jump to the deadline

Inject a clock so five seconds can pass in a single assignment. Check bytes, ownership and expiry through real HTTP. The ephemeral port lets this proof run independently of the normal server.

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

  bytes = Buffer.from 'kite'
  first = waitForIt send 'files/60', bytes
  path = "download/#{first.id}"
  response = waitForIt fetch root + path
  assert.equal (waitForIt response.text()), 'kite'
  waitForIt send "revoke/#{first.id}", {owner:first.id}, 403
  waitForIt send "revoke/#{first.id}", {owner:first.owner}
  gone = waitForIt send path, nothing, 410
  assert.match gone.msg, /revoked/
  second = waitForIt send 'files/5', bytes
  clock.ms = second.untilMs
  late = waitForIt send "download/#{second.id}", nothing, 410
  assert.match late.msg, /expired/
  waitForIt send 'files/0', bytes, 400
  present 'Revocation and expiry stop new downloads.'
regardless
  waitForIt app.stop()
~~~

Run `npm test`. Expect **Revocation and expiry stop new downloads.** Find the line that reads back “kite”. Why do we check the file body as well as the HTTP status? A link that returned an empty file would still be broken.

## 05 / Transport the bytes unchanged

Check the File branch of request. JSON is useful when we send the owner key. For the upload send the file directly. The server uses the Content-Type header to choose the parser.

Replace the contents of **src/app.mamba**.

~~~mamba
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
~~~

## 06 / Retain the owner key in memory

Only show a link built from the public ID. The uploader can open another lease after revoking the first one or refreshing. Don’t put the owner secret in the URL or in the page text.

Append to **src/app.mamba**.

~~~mamba
blueprint Lease inheritsFrom Komponent
  state: -> {link:nothing, note:'Share a practice file on this machine.', busy:no}

  upload: (event) =>
    event.preventDefault()
    data = make FormData event.target
    @setState {busy:yes}
    attempt
      link = waitForIt request "files/#{data.get('seconds')}", data.get('file')
      @setState {link, note:'Copy the link address. Keep this owner tab open.'}
    onFail issue
      @setState {note:issue.message}
    regardless
      @setState {busy:no}

  revoke: =>
    link = @state.link
    @setState {busy:yes}
    attempt
      waitForIt request "revoke/#{link.id}", {owner:link.owner}
      @setState {link:nothing, note:'Link revoked. Previously downloaded copies still exist.'}
    onFail issue
      @setState {note:issue.message}
    regardless
      @setState {busy:no}
~~~

## 07 / Switch between uploader and owner

The actual download goes directly to Wardell. It is an ordinary link, so the recipient never needs the uploader’s tab. The displayed deadline is a local rendering of the server timestamp.

Append to **src/app.mamba**.

~~~mamba
  present: ->
    link = @state.link
    section =>
      p '.highlight', {role:'status'}, @state.note
      if link
        a {href:"/api/download/#{link.id}"}, 'Download practice file'
        p "Expires at #{make Date(link.untilMs).toLocaleTimeString()}"
        button {onclick:@revoke, disabled:@state.busy}, 'Revoke link'
      otherwise
        form {onsubmit:@upload}, =>
          label =>
            span 'File'
            input {type:'file', name:'file', required:yes}
          label =>
            span 'Lifetime in seconds'
            input {type:'number', name:'seconds', min:5, max:600, value:60, required:yes}
          button {disabled:@state.busy}, 'Upload'

mount Lease, document.querySelector('#app')
~~~

## 08 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4629/](http://127.0.0.1:4629/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Download a test file in a second browser, revoke its link and retry.

1. Create a tiny file named practice.txt containing the word **kite**. Upload it with 60 seconds selected. Keep the owner tab open. Copy the link address into a second browser profile on this same machine.
2. Read the downloaded copy as text. Back in the owner tab, click **Revoke link**. Paste the original address into the second browser again. Check the “Link revoked” response, then read your original download again.
3. Upload a fresh copy with a five-second lease and wait six seconds. Open the link to see the expiry message. Anyone who obtains a live link can fetch the practice file.

![Short Lease after the demonstration](images/proof.png)


## 09 / Take another pass

**Give an expired link a useful message.**

Compare the two 410 responses. The revoked case asks the reader to contact the sender. Expiry explicitly asks for a new link. To make this clearer, include the original deadline in the expired message using `new Date`’s MambaScript equivalent `make Date(row.untilMs)` and its `toISOString()` method. Keep the test’s “expired” keyword. Never return the private owner key.

## 10 / Reset and rehearse the release

Restart Wardell to forget every link and byte. Refreshing only the owner tab loses its revoke key. The link remains valid until its deadline or server restart. Only the first 24 uploads fit in one run.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4629/](http://127.0.0.1:4629/) in a fresh browser context and repeat the proof. This is a Node deployment rehearsal. Keep app.mamba, actions.mamba, the built public folder and installed dependencies together. Restarting clears the server records. Finish with **Ctrl+C**. Nothing needs to leave loopback.
