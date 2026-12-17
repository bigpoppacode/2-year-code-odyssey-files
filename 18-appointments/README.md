# 18 · Build an Appointment Booking App in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**What happens when two people want the same haircut at noon?**

Two phones say noon is free. Both are telling the truth about a screen they saw a second ago. Which action settles the argument?

In **Noon Chair** we’ll work on **scheduling**. Publish available times for a barber. Let a client reserve a slot, cancel it and watch it reappear on the calendar.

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

Visit [the local app](http://127.0.0.1:4618/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Give noon a single owner

A slot has one string for its owner. An empty string means the chair is free. Recheck that string after the write lock is acquired. The read view gives each person a pair of answers without revealing someone else’s name.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
seed = -> {slots: []}

view = (db, me, route) ->
  slots = db.slots.map (slot) ->
    {time:slot.time, open: not slot.guest, mine:slot.guest is me}
  {slots}

edit = (db, me, action, take) ->
  time = take 'time'
  slot = db.slots.find (item) -> item.time is time
  if action is 'publish'
    panic problem 403, 'Only Ren manages the calendar.' unless me is 'Ren'
    unless /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$/.test(time) and Number.isFinite(Date.parse(time + 'Z')) and make Date(time + 'Z').toISOString().slice(0,16) is time
      panic problem 400, 'Pick a calendar time.'
    panic problem 409, 'Already listed.' if slot
    db.slots.push {time, guest:''}
    db.slots.sort (a,b) -> a.time.localeCompare b.time
    return 'Time published.'
  if action in ['book','cancel']
    panic problem 404, 'Time missing.' unless slot
    panic problem 403, 'Choose a client.' if me is 'Ren'
    if action is 'book'
      panic problem 409, 'Just taken. Choose another.' if slot.guest
      slot.guest = me
      return 'See you then.'
    panic problem 403, 'Only the client can cancel.' unless slot.guest is me
    slot.guest = ''
    return 'Time released.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Show who can cancel

Display dates and times using the shop’s wall clock. A local date-time input preserves those digits. A published start is one appointment in this exercise. Duration, time zones and reminders belong to a larger calendar.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  slot: (item, me) ->
    time = item.time
    div '.card', {key:time}, =>
      p '.tag', time.slice(0,10)
      h2 time.slice(11)
      if item.mine
        @act 'Cancel', 'cancel', {time}
      else if item.open and me isnt 'Ren'
        @act 'Reserve', 'book', {time}
      otherwise
        strong if item.open then 'Available' otherwise 'Reserved'

  screen: (data, me, route) ->
    div '.paper', =>
      p '.tag', 'Barber / Ren · shop time'
      h2 'Cut calendar'
      p 'One chair per start time. Kai and Sol can reserve.'
    if me is 'Ren'
      div '.card', =>
        @compose 'Publish time', 'publish', =>
          @field 'Appointment', 'time', {type:'datetime-local'}
    p 'Ren has no times posted yet.' unless data.slots.length
    div '.tiles', =>
      forEvery item in data.slots
        @slot item, me

mount Lesson, document.querySelector('#app')
```

## 4 · Watch a slot disappear

Run `npm start` and reopen [the app](http://127.0.0.1:4618/). Wait for the next automatic check after another player acts.

**On-screen proof** — Reserve a time, check availability from a second browser and cancel the booking.

Ren publishes March 9, 2027 at 12:00. Open Kai and Sol. Click Reserve in Kai. Watch Sol’s card change to Reserved. Return to Kai and click Cancel. Both clients have Reserve again.

**Try this next** — Race two reservations. Show which browser gets the last slot.

![Noon Chair · proof](images/proof.png)

![Noon Chair · available](images/available.png)

## 5 · Race for the same chair

**Handle two users requesting the same time.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

Race Kai and Sol against one start time. A lock makes the next writer read the first booking before deciding. The loser receives 409. Run the simultaneous requests in the test below to catch the race even when your mouse is slow. Verify the loser cannot cancel the winner’s slot.

</details>

## 6 · Check both reservation attempts

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  time = '2027-03-09T12:00'
  waitForIt send kai, 'publish', {time}, 403
  waitForIt send ren, 'publish', {time}
  waitForIt send ren, 'publish', {time}, 409
  results = waitForIt Promise.all [send(kai,'book',{time},0), send(sol,'book',{time},0)]
  assert.equal results.filter((item) -> item.message is 'See you then.').length, 1
  a = waitForIt read kai
  b = waitForIt read sol
  assert.notEqual a.slots[0].mine, b.slots[0].mine
  winner = if a.slots[0].mine then kai otherwise sol
  other = if winner is kai then sol otherwise kai
  waitForIt send other, 'book', {time}, 409
  waitForIt send other, 'cancel', {time}, 403
  waitForIt send winner, 'cancel', {time}
  again = waitForIt read other
  assert.equal again.slots[0].open, yes
  present 'Exactly one winner at noon. Only the winner can release the chair.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4718 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4718/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
