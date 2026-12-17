# 28 · Build a Live Polling App in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**How fast can a phone vote change this chart?**

Kai votes for Midnight. Sol picks Sunrise. Midnight still has one vote, so why did its bar shrink by half?

In **Encore** we’ll work on **shared tallies**. Share a room code between tabs. Cast votes from two simulated phones and watch the results change on your screen.

## 1 · Start with a connected screen

Use Node 24 and npm. Keep two folders side by side. Leave `completed/` untouched as a reference. In the folder containing this guide run the following in a terminal.

```sh
cp -R starter work
cd work
npm ci
npm test
npm run build
npm start
```

Visit [the local app](http://127.0.0.1:4628/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Count one vote per player

The vote supplies the song. The server supplies the player. Divide each count by the same total, protecting the empty room from division by zero. The fixed room code makes it easy to rejoin this single poll. It is a classroom label anyone can share.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
tracks = ['Sunrise','Midnight']
code = 'BEAT'
seed = -> {votes:[], closed:no}

view = (db, me, route) ->
  return {join:yes} unless me is 'Ren' or route is code
  total = db.votes.length
  voted = db.votes.some (vote) -> vote.by is me
  bars = tracks.map (name) ->
    count = db.votes.filter((vote) -> vote.track is name).length
    percent = if total then Math.round(count * 100 / total) otherwise 0
    {name, count, percent}
  {code, total, voted, bars, closed:db.closed}

edit = (db, me, action, take) ->
  if action is 'close'
    panic problem 403, 'Host only.' unless me is 'Ren'
    db.closed = yes
    return 'Final tally locked.'
  if action is 'vote'
    panic problem 404, 'Wrong room.' unless take('code') is code
    panic problem 409, 'Poll closed.' if db.closed
    panic problem 409, 'You voted already.' if db.votes.some((vote) -> vote.by is me)
    track = take 'track'
    panic problem 400, 'Choose a song.' unless track in tracks
    db.votes.push {by:me, track}
    return 'Your vote counted.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Turn counts into percentages

The shell checks the latest result every 1.2 seconds. Each card prints the count and percent as well as drawing a bar. Anyone can follow the result without relying on color. The host also gets a closing button.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  join: (event) =>
    event.preventDefault()
    code = make FormData(event.target).get('code')
    location.hash = code.trim().toUpperCase()

  bar: (item, data) ->
    div '.card', =>
      p '.tag', item.name
      h2 "#{item.percent}% · #{item.count} of #{data.total}"
      div '.track', =>
        div '.fill', {style:"width: #{item.percent}%"}
      unless data.closed or data.voted
        @act "Vote #{item.name}", 'vote', {code:data.code, track:item.name}

  screen: (data, me, route) ->
    if data.join
      return form '.card', {onsubmit:@join}, =>
        h2 'Join the audience'
        p 'Check the code with Ren.' if route
        @field 'Room code', 'code'
        button 'Join'
    div '.paper', =>
      p '.tag', "Room #{data.code}"
      h2 'One more song?'
      p if data.closed then 'Final result' otherwise 'Voting live · one vote per player'
    forEvery item in data.bars
      @bar item, data
    @act 'Close poll', 'close' if me is 'Ren' and not data.closed

mount Lesson, document.querySelector('#app')
```

The server listens only on this computer. The phone exercise uses mobile browser emulation. For physical Android devices you can use a separate USB localhost port forwarding session for each device with the host and device ports both set to 4628. Use fictional votes and keep the app off public networks.

## 4 · Watch two voters change a chart

Run `npm start` and reopen [the app](http://127.0.0.1:4628/). Wait for the next automatic check after another player acts.

**On-screen proof** — Vote from two phone-sized browser sessions and watch the chart change without reloading.

On the desktop choose Ren. For two phones use two independent browser sessions on the same computer. In each enable the mobile viewport at 390 pixels wide. Choose Kai and Sol. Enter BEAT in both. Kai votes Sunrise. Watch Ren’s bar reach 100%. Sol votes Midnight. Both bars now read 50% without reloading. Ren votes Sunrise for 67% and 33%.

**Try this next** — Freeze a tie, cast one vote and recalculate both percentages.

![Encore · proof](images/proof.png)

![Encore · voter](images/voter.png)

![Encore · tie](images/tie.png)

## 5 · Close the room

**Close the poll and freeze the tally.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

Use a fresh poll. Cast one vote, then have Ren close it. Sol’s buttons disappear on the next read. A delayed request still reaches the server, which checks closed before counting. The test freezes a tie and tries to submit a late host vote.

</details>

## 6 · Hold the final score

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  guest = waitForIt read kai, 'OTHER'
  assert.equal guest.join, yes
  waitForIt send kai, 'vote', {code:'NO',track:'Sunrise'}, 404
  waitForIt send kai, 'vote', {code:'BEAT',track:'Sunrise'}
  waitForIt send kai, 'vote', {code:'BEAT',track:'Sunrise'}, 409
  waitForIt send sol, 'vote', {code:'BEAT',track:'Midnight'}
  tie = waitForIt read ren
  assert.equal tie.bars[0].percent, 50
  waitForIt send sol, 'close', {}, 403
  waitForIt send ren, 'close'
  waitForIt send ren, 'vote', {code:'BEAT',track:'Midnight'}, 409
  after = waitForIt read ren
  assert.deepEqual after.bars, tie.bars
  present 'One vote per player, a tie and a frozen chart.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4728 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4728/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
