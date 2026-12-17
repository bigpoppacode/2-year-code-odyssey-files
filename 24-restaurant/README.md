# 24 · Build a Restaurant Ordering App in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**How does the kitchen know which order is mine?**

The cook calls “rice bowl” and three people stand up. Give the cook a number worth calling.

In **Rice & Lime** we’ll work on **order states**. Customize a meal and send it to the kitchen. Open the kitchen screen, mark it ready and check the customer’s pickup status.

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

Visit [the local app](http://127.0.0.1:4624/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Enforce the order of a meal

Write the three states on paper. Connect Cooking to Ready with Ren’s name over the arrow. Connect Ready to Collected with the customer’s name. Every change checks the ticket number, actor and current state before moving it a single step.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
seed = -> {tickets: []}

view = (db, me, route) ->
  tickets = db.tickets.filter (ticket) -> me is 'Ren' or ticket.customer is me
  {tickets}

edit = (db, me, action, take) ->
  if action is 'order'
    panic problem 403, 'Choose a diner.' if me is 'Ren'
    id = String(101 + db.tickets.length)
    db.tickets.push {id, customer:me, request:take('request'), status:'Cooking'}
    return "Ticket #{id} sent."
  if action in ['ready','pickup']
    ticket = db.tickets.find (item) -> item.id is take('id')
    panic problem 404, 'Ticket missing.' unless ticket
    if action is 'ready'
      panic problem 403, 'Kitchen only.' unless me is 'Ren'
      panic problem 409, 'Check the ticket status.' unless ticket.status is 'Cooking'
      ticket.status = 'Ready'
      return 'Call the number.'
    panic problem 403, 'Wrong diner.' unless me is ticket.customer
    panic problem 409, 'Pickup requires a ready ticket.' unless ticket.status is 'Ready'
    ticket.status = 'Collected'
    return 'Enjoy your bowl.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Give the kitchen a queue

One card serves two audiences. A kitchen worker sees every ticket. A diner sees only their own. The text on the button includes the number so an identical meal stays easy to distinguish.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  meal: (item, kitchen) ->
    id = item.id
    div '.card', {key:id}, =>
      p '.tag', "Rice bowl / #{item.customer}"
      h2 "№ #{id}"
      p item.request
      strong item.status
      if kitchen and item.status is 'Cooking'
        @act "Ready #{id}", 'ready', {id}
      if not kitchen and item.status is 'Ready'
        @act "Collect #{id}", 'pickup', {id}

  screen: (data, me, route) ->
    kitchen = me is 'Ren'
    div '.paper', =>
      p '.tag', 'Lunch service / Ren runs the kitchen'
      h2 if kitchen then 'Kitchen tickets' otherwise 'Your pickup counter'
    unless kitchen
      div '.card', =>
        @compose 'Order rice bowl', 'order', =>
          @field 'How would you like it?', 'request', {placeholder:'Extra lime, no onions…'}
    p 'Waiting for the first order.' unless data.tickets.length
    div '.tiles', =>
      forEvery item in data.tickets
        @meal item, kitchen

mount Lesson, document.querySelector('#app')
```

## 4 · Call out an order number

Run `npm start` and reopen [the app](http://127.0.0.1:4624/). Wait for the next automatic check after another player acts.

**On-screen proof** — Send two meals with different customizations and mark just one ready.

Open Ren, Kai and Sol in three tabs. Have Kai order extra lime first. Sol orders no onions. In Ren’s tab mark 101 ready. Only Kai sees Collect 101. Watch 102 remain Cooking. Try the same experiment with identical requests and follow the numbers.

**Try this next** — Follow two identical meals with different order numbers to pickup.

![Rice & Lime · proof](images/proof.png)

![Rice & Lime · collected](images/collected.png)

## 5 · Try to collect dinner twice

**Prevent a second pickup of the same order.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

Collect 101 once. The button disappears. A second request could still arrive from a stale tab. The server checks that the ticket is Ready before changing it. In the test the second pickup returns 409 and the history still says Collected.

</details>

## 6 · Test each handoff

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  waitForIt send kai, 'order', {request:'Extra lime'}
  waitForIt send sol, 'order', {request:'No onions'}
  waitForIt send sol, 'ready', {id:'101'}, 403
  waitForIt send kai, 'pickup', {id:'101'}, 409
  waitForIt send ren, 'ready', {id:'101'}
  queue = waitForIt read ren
  assert.deepEqual queue.tickets.map((ticket) -> ticket.status), ['Ready','Cooking']
  waitForIt send sol, 'pickup', {id:'101'}, 403
  waitForIt send kai, 'pickup', {id:'101'}
  waitForIt send kai, 'pickup', {id:'101'}, 409
  done = waitForIt read kai
  assert.equal done.tickets.length, 1
  assert.equal done.tickets[0].status, 'Collected'
  present 'Only 101 was called. Nobody collected it twice.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4724 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4724/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
