# Last Call

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 39 · Build an eBay-Style Auction Site in MambaScript**

**Which bid wins if my screen says there’s still a second left?**

The last bid is the biggest one. Everyone in the room saw the bidder hit the button before zero. Should they win? Make two clocks disagree and put the deciding timestamp next to the bid history.

![Last Call in the browser](images/open.png)

## 01 / Set up the workshop

List an item and place competing bids from two accounts. Close bidding at the deadline and show the winner using practice money.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4639/](http://127.0.0.1:4639/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Read the supplied `app.mamba`. Wardell runs on loopback and mounts the routes you register under `/api`. Each process starts empty. Keep one process running during the demonstration and use separate browser contexts for different people. Never expose this practice server to the public. It assumes trusted local participants and has no durable database.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Use an account key instead of a typed bidder name

Create a disposable account for each browser. The account key stays in the tab and accompanies writes. Look up the name on the server. Never take the bidder’s name from the bid body.

Replace the contents of **actions.mamba**.

~~~mamba
grab {randomBytes} from 'node:crypto'
grab {problem} from '@codecomeup/wardell'

token = -> randomBytes(16).toString 'hex'

install = (api, now) ->
  accounts = make Map()
  market = {lot:nothing}

  api.post '/accounts', (ctx) ->
    name = String(ctx.request.body?.name or '').trim()
    unless /^[a-zA-Z]{2,16}$/.test name
      panic problem 400, 'Use 2 to 16 letters.'
    names = Array.from accounts.values()
    if names.some (other) -> other.toLowerCase() is name.toLowerCase()
      panic problem 409, 'Choose an unused name.'
    key = token()
    accounts.set key, name
    {key, name}

  account = (ctx) ->
    name = accounts.get ctx.request.body?.key
    panic problem 403, 'Create a practice account.' unless name
    name
~~~

## 03 / Create one deadline

Derive the deadline by adding the chosen duration to the server clock. Read the same deadline when displaying the lot. Deriving the winner from accepted bids means a sleeping tab never needs to wake up and close the auction.

Append to **actions.mamba**.

~~~mamba
  api.post '/list', (ctx) ->
    seller = account ctx
    panic problem 409, 'A lot already exists.' if market.lot
    data = ctx.request.body
    title = String(data.title or '').trim()
    seconds = data.seconds
    unless title and title.length <= 60 and Number.isInteger(seconds) and 5 <= seconds <= 120
      panic problem 400, 'Use a short title and 5–120 whole seconds.'
    deadline = now() + seconds * 1000
    market.lot = {seller, title, deadline, bids:[]}
    {note:'Listing open.'}

  api.get '/lot', ->
    lot = market.lot
    return {lot:nothing} unless lot
    left = Math.max 0, lot.deadline - now()
    winner = if left is 0 then lot.bids.at(-1) or nothing otherwise nothing
    {lot, seconds:Math.ceil(left / 1000), winner}
~~~

## 04 / Guard the winning line

Record server time as the bid handler begins. Reject the deadline itself and everything later. Whole credits avoid rounding. Accepted bids are strictly increasing, so the last accepted bid is also the largest. There are no withdrawals in this exercise.

Append to **actions.mamba**.

~~~mamba
  api.post '/bid', (ctx) ->
    received = now()
    bidder = account ctx
    lot = market.lot
    panic problem 404, 'No current listing.' unless lot
    panic problem 403, 'Sellers cannot bid.' if bidder is lot.seller
    if received >= lot.deadline
      panic problem 409, "Bidding closed. Received #{make Date(received).toISOString()}"
    amount = ctx.request.body.amount
    best = lot.bids.at(-1)?.amount or 0
    unless Number.isInteger(amount) and best < amount <= 10000
      panic problem 400, "Offer more than #{best}, up to 10000 whole credits."
    lot.bids.push {bidder, amount, received}
    {note:"Accepted #{amount} credits."}

share install
~~~

## 05 / Freeze two clocks

Begin at 1000 ms. The seller grants five seconds so the exact cutoff is 6000 ms. Juniper’s final request carries a misleading client clock. The handler only trusts the server. Check the winner, the number of entries and the unchanged winning timestamp.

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

  seller = waitForIt send 'accounts', {name:'Studio'}
  one = waitForIt send 'accounts', {name:'Juniper'}
  two = waitForIt send 'accounts', {name:'Reed'}
  waitForIt send 'list', {key:seller.key, title:'Paper telescope', seconds:5}
  waitForIt send 'bid', {key:seller.key, amount:5}, 403
  waitForIt send 'bid', {key:'unknown', amount:5}, 403
  waitForIt send 'bid', {key:one.key, amount:12}
  waitForIt send 'bid', {key:two.key, amount:12}, 400
  clock.ms = 5999
  waitForIt send 'bid', {key:two.key, amount:18}
  before = waitForIt send 'lot'
  assert.equal before.winner, nothing
  clock.ms = 6000
  waitForIt send 'bid', {key:one.key, amount:30, clientTime:5000}, 409
  after = waitForIt send 'lot'
  assert.equal after.lot.bids.length, 2
  assert.deepEqual after.winner, {bidder:'Reed', amount:18, received:5999}
  present 'The late bid cannot change the winner.'
regardless
  waitForIt app.stop()
~~~

Run `npm test`. Expect **The late bid cannot change the winner.** When the server clock reaches 6000 the test also sends a client time of 5000. Imagine giving the bidder the power to set the remaining time. Which result would you lose?

## 06 / Poll a public snapshot

Poll every half second from each signed-in tab. A pending request blocks another poll. The server may have crossed the deadline since it sent the last snapshot. Submit the bid anyway and show the real response.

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

stamp = (ms) -> make Date(ms).toISOString()

blueprint Auction inheritsFrom Komponent
  state: -> {name:'', view:nothing, note:''}

  komponentDidMount: ->
    @timer = setInterval @sync, 500

  komponentWillUnmount: ->
    clearInterval @timer

  sync: =>
    return unless @key and not @waiting
    @waiting = yes
    attempt
      view = waitForIt request 'lot'
      @setState {view}
    onFail issue
      @setState {note:issue.message}
    regardless
      @waiting = no
~~~

## 07 / Attach the account to every write

Read the selected form before awaiting the network. FormData returns strings, so convert the two numeric fields explicitly. The server validates them again. No bid form supplies a timestamp.

Append to **src/app.mamba**.

~~~mamba
  send: (event) =>
    event.preventDefault()
    fields = make FormData event.target
    path = event.target.id
    data = {key:@key}
    if path is 'accounts'
      data.name = fields.get 'name'
    else if path is 'list'
      data.title = fields.get 'title'
      data.seconds = Number fields.get('seconds')
    otherwise
      data.amount = Number fields.get('amount')
    attempt
      result = waitForIt request path, data
      if result.key
        @key = result.key
        @setState {name:result.name, note:''}
      otherwise
        @setState {note:result.note}
      @sync()
    onFail issue
      @setState {note:issue.message}
~~~

## 08 / Keep the receipts on screen

The exact deadline and each accepted timestamp use the same UTC format. Give the seller a read-only view. The server also guards against a seller submitting a bid from outside the form.

Append to **src/app.mamba**.

~~~mamba
  board: (view) ->
    lot = view.lot
    h2 lot.title
    p "Seller · #{lot.seller} / Closes #{stamp(lot.deadline)}"
    if view.seconds
      strong '.highlight', "#{view.seconds} seconds left"
    else if view.winner
      strong '.highlight', "Winner · #{view.winner.bidder} · #{view.winner.amount} credits"
    otherwise
      strong 'Closed without bids'
    forEvery row in lot.bids
      div '.card.row', =>
        strong "#{row.bidder} · #{row.amount}"
        span stamp(row.received)
    unless lot.seller is @state.name
      form {id:'bid', key:'bid', onsubmit:@send}, =>
        input {name:'amount', type:'number', min:1, max:10000, required:yes, placeholder:'Credits', 'aria-label':'Credits'}
        button 'Place bid'

  present: ->
    section =>
      p {role:'status'}, @state.note
      unless @state.name
        form {id:'accounts', key:'accounts', onsubmit:@send}, =>
          h2 'Create a practice account'
          input {name:'name', placeholder:'Invented name', 'aria-label':'Name', required:yes}
          button 'Create account'
      otherwise
        span '.eyebrow', "Signed in · #{@state.name}"
        if @state.view?.lot
          @board @state.view
        else if @state.view
          form {id:'list', key:'list', onsubmit:@send}, =>
            h2 'List an item or wait for a seller'
            input {name:'title', placeholder:'Item', 'aria-label':'Item', required:yes}
            label =>
              span 'Seconds'
              input {name:'seconds', type:'number', min:5, max:120, value:30, required:yes}
            button 'List item'

mount Auction, document.querySelector('#app')
~~~

## 09 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4639/](http://127.0.0.1:4639/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Submit two practice bids and reject a third that arrives after closing.

1. Open three independent profiles on this machine. Create practice accounts **Studio**, **Juniper** and **Reed**. In Studio list **Paper telescope** for 30 seconds. The seller cannot bid.
2. In Juniper submit **12**. Watch Reed’s screen update. In Reed submit **18**. In Juniper type **30** and leave it sitting there.
3. Wait for the winner. Now submit Juniper’s **30**. Look for “Bidding closed” and check that Reed still wins with 18. Keep the form active after closing to demonstrate a stale screen. The bid history shows server receipt times in UTC.

![Last Call after the demonstration](images/proof.png)


## 10 / Take another pass

**Handle equal bids consistently.**

Before closing, have Juniper match Reed’s 18. The server requires a strictly larger amount. An equal offer keeps the earlier accepted bidder in front and leaves the history unchanged. Two simultaneous equal offers have the same result because no asynchronous work separates comparison and insertion in this single process.

## 11 / Reset and rehearse the release

Restart Wardell and reload every tab to forget the auction and all accounts. This is a single-lot rehearsal. Each practice account lasts for one session, with no password recovery, checkout or real currency.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4639/](http://127.0.0.1:4639/) in a fresh browser context and repeat the proof. This is a Node deployment rehearsal. Keep app.mamba, actions.mamba, the built public folder and installed dependencies together. Restarting clears the server records. Finish with **Ctrl+C**. Nothing needs to leave loopback.
