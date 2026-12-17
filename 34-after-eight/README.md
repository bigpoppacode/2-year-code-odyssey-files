# After Eight

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 34 · Build a Multiplayer Trivia Game in MambaScript**

**What happens when an answer arrives after the buzzer?**

You tap an answer at seven seconds. Your packet gets there at eight. Does the scoreboard care how fast your thumb was? Run two browsers side by side and put the decision in a third place, the server.

![After Eight in the browser](images/open.png)

## 01 / Set up the workshop

Host a quiz, invite friends with a room code and race the clock. Reveal each answer before showing the leaderboard.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4634/](http://127.0.0.1:4634/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Read the supplied `app.mamba`. Wardell runs on loopback and mounts the routes you register under `/api`. Each process starts empty. Keep one process running during the demonstration and use separate browser contexts for different people. Never expose this practice server to the public. It assumes trusted local participants and has no durable database.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Seat the host and the players

The short code locates a room. A separate random key identifies each player and the host. Keep correct answers in this server file. Joining closes when the first question starts. Codes and handles are only for trusted practice participants.

Replace the contents of **actions.mamba**.

~~~mamba
grab {randomBytes} from 'node:crypto'
grab {problem} from '@codecomeup/wardell'

token = -> randomBytes(16).toString 'hex'

install = (api, now) ->
  quiz = [
    {prompt:'How many sides does a hexagon have?', choices:['Five','Six','Eight'], answer:'Six'}
    {prompt:'Which planet is closest to the Sun?', choices:['Mars','Venus','Mercury'], answer:'Mercury'}
  ]
  rooms = make Map()
  api.post '/host', ->
    code = token().slice(0,6).toUpperCase()
    panic problem 409, 'Please try again.' if rooms.has code
    host = token()
    rooms.set code, {host, players:[], phase:'lobby', index:-1, deadline:0}
    {code, key:host}

  locate = (ctx) ->
    room = rooms.get ctx.params.code
    panic problem 404, 'Check the room code.' unless room
    room

  api.post '/join/:code', (ctx) ->
    room = locate ctx
    name = String(ctx.request.body?.name or '').trim()
    unless room.phase is 'lobby' and /^[a-zA-Z]{1,14}$/.test(name)
      panic problem 400, 'Join before play with 1–14 letters.'
    if room.players.some (player) -> player.name is name
      panic problem 409, 'Choose another name.'
    key = token()
    room.players.push {name, key, score:0, choice:''}
    {code:ctx.params.code, key}
~~~

## 03 / Advance a room one phase at a time

Only an authenticated host can advance. Each press carries the phase and the question index the host saw. If the same request arrives twice, it cannot skip the next screen. Keep an expired round in the playing phase until the host reveals.

Append to **actions.mamba**.

~~~mamba
  api.post '/advance/:code', (ctx) ->
    room = locate ctx
    data = ctx.request.body or {}
    panic problem 403, 'Host only.' unless data.key is room.host
    unless data.phase is room.phase and data.index is room.index
      panic problem 409, 'Wait for the latest screen.'
    if room.phase is 'playing'
      panic problem 409, 'Wait for the buzzer.' if now() < room.deadline
      room.phase = 'answer'
    else if room.phase is 'answer'
      room.phase = 'scores'
    otherwise
      unless room.players.length and room.index + 1 < quiz.length
        panic problem 409, 'Check the players and rounds.'
      room.index += 1
      room.phase = 'playing'
      room.deadline = now() + 8000
      forEvery player in room.players
        player.choice = ''
    {note:'Room updated.'}
~~~

## 04 / Mark only an on-time first answer

Take one time reading on the server. Equality belongs to the late side of the boundary. An accepted guess spends the player’s attempt whether it earns a point or not. Reject a delayed guess from the previous round even if its text happens to match.

Append to **actions.mamba**.

~~~mamba
  api.post '/guess/:code', (ctx) ->
    received = now()
    room = locate ctx
    data = ctx.request.body or {}
    player = room.players.find (row) -> row.key is data.key
    panic problem 403, 'Players only.' unless player
    unless room.phase is 'playing' and data.index is room.index and received < room.deadline
      panic problem 409, 'Too late. That round is closed.'
    panic problem 409, 'Already answered.' if player.choice
    question = quiz[room.index]
    panic problem 400, 'Unknown answer.' unless question.choices.includes data.choice
    player.choice = data.choice
    player.score += 1 if player.choice is question.answer
    {note:"Locked in · #{player.choice}"}
~~~

## 05 / Decide what the room can see

Send only public rows. Even a curious player reading network responses cannot see scores before the leaderboard phase. Map each score to the first equal score to give ties the same rank.

Append to **actions.mamba**.

~~~mamba
  api.get '/room/:code', (ctx) ->
    room = locate ctx
    question = quiz[room.index]
    names = room.players.map (player) -> player.name
    seconds = Math.max 0, Math.ceil((room.deadline - now()) / 1000)
    view = {names, seconds, phase:room.phase, index:room.index, last:room.index is quiz.length - 1}
    if room.phase is 'playing'
      view.prompt = question.prompt
      view.choices = question.choices
    if room.phase in ['answer','scores']
      view.answer = question.answer
    if room.phase is 'scores'
      order = room.players.slice().sort (a,b) -> b.score - a.score
      view.ranks = order.map (player) ->
        rank = order.findIndex (other) -> other.score is player.score
        {rank:rank + 1, name:player.name, score:player.score}
    view

share install
~~~

## 06 / Move one millisecond across the line

The fake clock begins at 1000, so the deadline is 9000. Try the same correct answer at 8999 and 9000. Check the response shape before and after each host action.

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

  host = waitForIt send 'host', {}
  code = host.code
  a = waitForIt send "join/#{code}", {name:'Moss'}
  b = waitForIt send "join/#{code}", {name:'Fern'}
  advance = (phase, index, status = 200) ->
    send "advance/#{code}", {key:host.key, phase, index}, status
  waitForIt advance 'lobby', -1
  first = waitForIt send "room/#{code}"
  assert.equal Object.hasOwn(first,'answer'), no
  waitForIt advance 'playing', 0, 409
  clock.ms = 8999
  waitForIt send "guess/#{code}", {key:a.key, index:0, choice:'Six'}
  waitForIt send "guess/#{code}", {key:a.key, index:0, choice:'Six'}, 409
  clock.ms = 9000
  waitForIt send "guess/#{code}", {key:b.key, index:0, choice:'Six'}, 409
  waitForIt advance 'playing', 0
  reveal = waitForIt send "room/#{code}"
  assert.equal reveal.answer, 'Six'
  assert.equal Object.hasOwn(reveal,'ranks'), no
  waitForIt advance 'answer', 0
  board = waitForIt send "room/#{code}"
  assert.deepEqual board.ranks.map((row) -> row.score), [1,0]
  present 'One millisecond separates two correct guesses.'
regardless
  waitForIt app.stop()
~~~

Run `npm test`. Expect **One millisecond separates two correct guesses.** Compare the last accepted answer with the first rejected one. Both players know the answer. Their arrival times decide which one earns a point.

## 07 / Follow the room

Keep the temporary host or player token on the component. The room code can be shared, but the token identifies who is acting. Refresh the public view twice a second. A response in flight prevents overlapping refreshes. The clock on the screen is informational and never decides whether an answer counts.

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

blueprint Quiz inheritsFrom Komponent
  state: -> {view:nothing, note:''}

  komponentDidMount: ->
    @timer = setInterval @sync, 500

  komponentWillUnmount: ->
    clearInterval @timer

  sync: =>
    return unless @session and not @loading
    @loading = yes
    attempt
      view = waitForIt request "room/#{@session.code}"
      @setState {view}
    onFail issue
      @setState {note:issue.message}
    regardless
      @loading = no

  enter: (path, name) ->
    attempt
      @session = waitForIt request path, {name}
      @host = path is 'host'
      @setState {note:''}
      @sync()
    onFail issue
      @setState {note:issue.message}

  join: (event) =>
    event.preventDefault()
    data = make FormData event.target
    code = data.get('code').trim().toUpperCase()
    @enter "join/#{encodeURIComponent(code)}", data.get('name')
~~~

## 08 / Render only the current phase

Each button captures the round it belongs to. Use the server’s answer on the reveal page. The host must click again to request the scores.

Append to **src/app.mamba**.

~~~mamba
  act: (path, view, choice) ->
    data = {key:@session.key, phase:view.phase, index:view.index, choice}
    attempt
      result = waitForIt request "#{path}/#{@session.code}", data
      @setState {note:result.note}
      @sync()
    onFail issue
      @setState {note:issue.message}

  room: (view) ->
    h2 if view.phase is 'lobby' then "Room #{@session.code}" otherwise "Round #{view.index + 1}"
    p "Players · #{view.names.join(', ') or 'Waiting for friends'}"
    if view.phase is 'playing'
      strong '.highlight', "#{view.seconds} seconds · #{view.prompt}"
      unless @host
        div '.buttons', =>
          view.choices.forEach (choice) =>
            button {onclick: => @act 'guess', view, choice}, choice
    if view.answer
      strong "Correct answer · #{view.answer}"
    if view.ranks
      forEvery row in view.ranks
        p '.card', "#{row.rank}. #{row.name} · #{row.score}"
    if @host and not (view.last and view.phase is 'scores')
      labels = {lobby:'Start round', playing:'Reveal answer', answer:'Show scores', scores:'Start round'}
      button {onclick: => @act 'advance', view}, labels[view.phase]

  present: ->
    section =>
      p {role:'status'}, @state.note
      if @state.view
        @room @state.view
      otherwise
        button {onclick: => @enter 'host', ''}, 'Host quiz'
        form '.card', {onsubmit:@join}, =>
          h2 'Join friends'
          input {name:'code', placeholder:'Room code', 'aria-label':'Room code', required:yes}
          input {name:'name', placeholder:'Name', 'aria-label':'Name', required:yes}
          button 'Join'

mount Quiz, document.querySelector('#app')
~~~

## 09 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4634/](http://127.0.0.1:4634/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Answer once on time and once late. Reveal the correct answer before the scores.

1. Press **Host quiz**. Share the room code with two other profiles on the same machine. In those windows join as **Moss** and **Fern** before starting. The host controls the reveal and does not play.
2. Press **Start round**. As Moss choose **Six** immediately. Wait until Fern sees 0 seconds, then choose **Five**. Read “Too late.” The answer buttons stay available for this experiment.
3. On the host, click **Reveal answer**. Check that everyone sees Six. Pause before pressing **Show scores**. Moss has one point and Fern has zero. Start the second question and finish with another reveal and leaderboard.

![After Eight after the demonstration](images/proof.png)


## 10 / Take another pass

**Decide how to display a tie.**

Have both players give the same correct answer in each round. The score sort groups equals, and the first index of that score plus one supplies a shared rank. With scores 2, 2, 1 you should read 1, 1, 3. To experiment with dense ranking instead, count the distinct scores strictly above each player and add one.

## 11 / Reset and rehearse the release

Restart the process and reload all three tabs for a fresh room. A reload discards the tab’s playing key. A host who refreshes must host a new room.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4634/](http://127.0.0.1:4634/) in a fresh browser context and repeat the proof. This is a Node deployment rehearsal. Keep app.mamba, actions.mamba, the built public folder and installed dependencies together. Restarting clears the server records. Finish with **Ctrl+C**. Nothing needs to leave loopback.
