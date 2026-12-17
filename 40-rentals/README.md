# 40 · Build an Airbnb-Style Rental Site in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Can I check in the day you check out?**

Draw boxes for Thursday night and Friday night. Put your pencil down before Saturday. Which day should the next guest be allowed to arrive?

In **Porchlight** we’ll work on **date intervals**. List a home, choose dates and calculate the cost of a stay. Book it from one account and see those dates disappear for the next guest.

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

Visit [the local app](http://127.0.0.1:4640/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Price the nights in a stay

Keep dates in year-month-day order so strings sort in calendar order. UTC midnight gives a stable ruler for counting days across clock changes. Check the parsed date against the original to reject impossible calendar entries. A stay covers its start and stops just before its finish. The same quote function prices a preview and checks the booking again under the write lock.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
seed = -> {homes:[], stays:[]}
day = 86400000

midnight = (text) ->
  return NaN unless /^\d{4}-\d{2}-\d{2}$/.test text
  stamp = Date.parse(text + 'T00:00:00Z')
  return NaN unless Number.isFinite(stamp) and make Date(stamp).toISOString().slice(0,10) is text
  stamp

quote = (db, home, start, finish) ->
  first = midnight start
  last = midnight finish
  nights = (last - first) / day
  return {error:'Choose 1 to 30 nights.'} unless 1 <= nights <= 30
  stays = db.stays.filter (item) -> item.home is home.id
  overlaps = stays.some (item) -> start < item.finish and item.start < finish
  open = []
  forEvery index in [0...14]
    date = make Date(first + index * day).toISOString().slice 0,10
    taken = stays.some (item) -> item.start <= date and date < item.finish
    open.push date unless taken
  {start, finish, nights, open, available:not overlaps, cost:nights * home.rate}

view = (db, me, route) ->
  [id, start, finish] = route.split '/'
  home = db.homes.find (item) -> item.id is id
  offer = quote(db, home, start, finish) if home and start and finish
  mine = db.stays.filter (item) -> item.guest is me
  {homes:db.homes, home, offer, mine}

edit = (db, me, action, take) ->
  if action is 'list'
    rate = Number take('rate')
    unless Number.isInteger(rate) and 1 <= rate <= 10000
      panic problem 400, 'Use a nightly rate from $1 to $10000.'
    id = String(db.homes.length + 1)
    db.homes.push {id, host:me, name:take('name'), rate}
    return 'Home listed.'
  if action is 'book'
    home = db.homes.find (item) -> item.id is take('id')
    panic problem 404, 'Home missing.' unless home
    panic problem 403, 'Choose another host.' if home.host is me
    start = take 'start'
    finish = take 'finish'
    offer = quote db, home, start, finish
    panic problem 400, offer.error if offer.error
    panic problem 409, 'Those nights were taken. Refresh.' unless offer.available
    db.stays.push {home:home.id, name:home.name, guest:me, start, finish, cost:offer.cost}
    return 'Practice stay reserved.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Show a guest the available dates

The address carries a home ID, check-in and checkout. Guests can compare the exact same request in separate tabs. Display an open-night list starting on the requested arrival. This two-week window helps another guest pick a date. A longer stay still checks the entire requested interval.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  dates: (event) =>
    event.preventDefault()
    fields = make FormData event.target
    id = @state.desk.data.home.id
    location.hash = [id, fields.get('start'), fields.get('finish')].join '/'
    @refresh()

  price: (home, offer, me) ->
    return p offer.error if offer.error
    div '.card', =>
      p '.tag', "#{offer.start} → #{offer.finish}"
      h2 "#{offer.nights} × $#{home.rate} = $#{offer.cost}"
      if offer.available
        p 'Available'
        unless home.host is me
          @act 'Reserve stay', 'book', {id:home.id, start:offer.start, finish:offer.finish}
      otherwise
        strong 'Unavailable'
      p 'Open nights · next 14 days from check-in'
      div '.days', =>
        forEvery date in offer.open
          span date

  screen: (data, me, route) ->
    div '.split', =>
      div '.card', =>
        h2 'List a home'
        @compose 'List home', 'list', =>
          @field 'Home name', 'name'
          @field 'Dollars per night', 'rate', {type:'number',min:1,max:10000}
        p '.tag', 'Explore homes'
        forEvery place in data.homes
          @link place.name, place.id
      div '.stack', =>
        if data.home
          div '.paper', =>
            p '.tag', "Host · #{data.home.host}"
            h2 data.home.name
            p "$#{data.home.rate} per night"
          form '.card', {onsubmit:@dates}, =>
            @field 'Check-in', 'start', {type:'date'}
            @field 'Checkout', 'finish', {type:'date'}
            button 'Check dates'
          @price data.home, data.offer, me if data.offer
        otherwise
          p 'Select a home to price a stay.'
        forEvery item in data.mine
          div '.card', =>
            p '.tag', 'Your stay'
            strong "#{item.name} · $#{item.cost}"
            p "#{item.start} → #{item.finish}"

mount Lesson, document.querySelector('#app')
```

Practice reservations only. Rates use whole dollars and omit taxes, fees and deposits. No cards or payments are involved.

## 4 · Try overlapping reservations

Run `npm start` and reopen [the app](http://127.0.0.1:4640/). Click Refresh in another tab to fetch a change.

**On-screen proof** — Reserve two nights and show another guest the dates that remain open.

Ren lists Lake cabin at $120. Refresh Kai, select Lake cabin, choose April 8 to April 10, 2027 and check dates. Read 2 × $120 = $240. Reserve stay. Open the same home and dates as Sol. The quote says Unavailable. April 8 and 9 have disappeared from the open list. The first open night is April 10.

**Try this next** — Put back-to-back stays on one calendar and count nights instead of dates.

![Porchlight · proof](images/proof.png)

![Porchlight · receipt](images/receipt.png)

![Porchlight · next guest](images/next-guest.png)

## 5 · Hand off the home on checkout day

**Allow check-in on the previous guest’s checkout date.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

As Sol check April 10 to April 12 and reserve. The two stays touch, but neither occupies the other’s nights. The strict comparisons in overlaps let the second arrival equal the first departure. Replace either with a less-than-or-equal sign on paper. Which guest would it turn away?

</details>

## 6 · Check the boundary twice

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  waitForIt send ren, 'list', {name:'Lake cabin',rate:'120'}
  stay = {id:'1',start:'2027-04-08',finish:'2027-04-10'}
  route = '1/2027-04-08/2027-04-10'
  before = waitForIt read kai, route
  assert.equal before.offer.cost, 240
  waitForIt send ren, 'book', stay, 403
  waitForIt send kai, 'book', stay
  waitForIt send sol, 'book', stay, 409
  waitForIt send sol, 'book', {id:'1',start:'2027-04-07',finish:'2027-04-11'}, 409
  waitForIt send sol, 'book', {id:'1',start:'2027-02-30',finish:'2027-03-03'}, 400
  after = waitForIt read sol, route
  assert.equal after.offer.available, no
  assert.equal after.offer.open[0], '2027-04-10'
  assert.equal after.mine.length, 0
  waitForIt send sol, 'book', {id:'1',start:'2027-04-10',finish:'2027-04-12'}
  second = waitForIt read sol
  assert.equal second.mine[0].cost, 240
  present 'Two reserved nights. Checkout is available to the next guest.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4740 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4740/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
