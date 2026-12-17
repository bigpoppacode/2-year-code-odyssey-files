# 14 · Build a Real-Time Chat App in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**What if I miss a message while I’m offline?**

Kai loses the network halfway through sound check. Ren keeps typing. When Kai comes back, who can repeat the missing line?

In **Sideband** we’ll work on **live messages**. Join one room from two browsers. Send a message, see it appear on the other screen and catch up after a refresh.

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

Visit [the local app](http://127.0.0.1:4614/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Save one message per send

A room name is a filter on saved messages. Start with an empty array. Assign the next number under the write lock and stamp the sender from the session. Watch the difference between a room the user can join and a private room. Anyone here can deliberately switch to Lounge.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
rooms = ['Studio','Lounge']
seed = -> {messages: []}

view = (db, me, route) ->
  room = if route in rooms then route otherwise 'Studio'
  messages = db.messages.filter (line) -> line.room is room
  {room, rooms, messages}

edit = (db, me, action, take) ->
  if action is 'send'
    room = take 'room'
    panic problem 400, 'Choose a room.' unless room in rooms
    id = db.messages.length + 1
    db.messages.push {id, room, by: me, text: take('text', 240)}
    return 'Delivered.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Keep each tab in its room

A new snapshot replaces the one on screen. The timer in the shell makes a request every 1.2 seconds. A key tells Kofu which bubble survives a redraw. Merging every response into the old list would repeat the same words. A slow connection can delay a poll.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  screen: (data, me, route) ->
    div '.split', =>
      div '.paper', =>
        p '.tag', 'On air / rooms'
        h2 data.room
        forEvery room in data.rooms
          @link "Join #{room}", room
        p 'Everyone can join either room.'
      div '.card', =>
        p '.tag', "#{data.messages.length} messages · checks every 1.2 s"
        p 'Start the conversation.' unless data.messages.length
        forEvery line in data.messages
          div '.bubble', {key:line.id}, =>
            strong "#{line.by}   "
            span line.text
        @compose 'Send', 'send', (=>
          @field 'Message', 'text', {maxlength:240}
        ), {room:data.room}

mount Lesson, document.querySelector('#app')
```

## 4 · Miss a message and catch up

Run `npm start` and reopen [the app](http://127.0.0.1:4614/). Wait for the next automatic check after another player acts.

**On-screen proof** — Put two tabs in one room and a third elsewhere. Verify who receives a message.

Open three tabs as Ren, Kai and Sol. Keep Ren and Kai in Studio. Click Join Lounge as Sol. Send “Sound check” from Ren and wait two seconds. Ren and Kai each see one line. Sol sees zero. Reload Kai. The same one line returns.

**Try this next** — Disconnect one screen, send a message, reconnect and count how many times it appears.

![Sideband · proof](images/proof.png)

![Sideband · reconnected](images/reconnected.png)

![Sideband · lounge](images/lounge.png)

## 5 · Reconnect without duplicates

**Reconnect a tab and avoid displaying the same message twice.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

Use the Network panel in Kai’s tab to go offline. Post “Second take” in Ren’s tab. Bring Kai online, wait for two reads and count exactly two bubbles in total. The replacement in Shell.sync and stable line.id give us that result. The API test reads the same snapshot twice.

</details>

## 6 · Read the same room twice

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  waitForIt send ren, 'send', {room:'Studio', text:'Sound check'}
  waitForIt send ren, 'send', {room:'Private', text:'Hi'}, 400
  waitForIt send kai, 'send', {room:'Studio', text:' '}, 400
  here = waitForIt read kai, 'Studio'
  there = waitForIt read sol, 'Lounge'
  assert.deepEqual here.messages, [{id:1, room:'Studio', by:'Ren', text:'Sound check'}]
  assert.deepEqual there.messages, []
  again = waitForIt read kai, 'Studio'
  assert.deepEqual again.messages, here.messages
  present 'Repeated reads keep one line. The other room stays quiet.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4714 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4714/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
