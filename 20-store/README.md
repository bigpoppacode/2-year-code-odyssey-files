# 20 · Build an Online Store in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**What should a receipt say if the price changes tomorrow?**

Tomorrow the zine goes up fifty cents. Someone brings in yesterday’s receipt. Can you reconstruct the sale without asking the current catalog?

In **Tiny Press** we’ll work on **cart and checkout**. Browse products, change quantities in a cart and place a test order. Show the customer a receipt and the seller a new order.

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

Visit [the local app](http://127.0.0.1:4620/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Keep the price paid at checkout

Give each buyer a pair of quantities in catalog order. The catalog has two fixed products. For each selected item copy its name, price in cents and quantity into a receipt. Ask the browser what total the customer saw. A disagreement stops the sale. Only the independently recomputed amount can become the order total.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
seed = ->
  products: [{name:'Zine', cents:850}, {name:'Print', cents:1200}]
  carts: {Kai:[0,0], Sol:[0,0]}
  orders: []

view = (db, me, route) ->
  orders = db.orders.filter (order) -> me is 'Ren' or order.buyer is me
  {orders, products:db.products, cart:db.carts[me] or []}

edit = (db, me, action, take) ->
  if action in ['price','add','remove']
    index = db.products.findIndex (item) -> item.name is take('name')
    panic problem 404, 'Choose an item.' if index < 0
    if action is 'price'
      panic problem 403, 'Seller only.' unless me is 'Ren'
      cents = Number take('cents')
      unless Number.isInteger(cents) and 1 <= cents <= 99999
        panic problem 400, 'Use whole cents between 1 and 99999.'
      db.products[index].cents = cents
      return 'Future orders use the new price.'
    panic problem 403, 'Choose a customer.' if me is 'Ren'
    change = if action is 'add' then 1 otherwise -1
    quantity = db.carts[me][index] + change
    panic problem 400, 'Use 0 to 9 copies.' unless 0 <= quantity <= 9
    db.carts[me][index] = quantity
    return 'Cart updated.'
  if action is 'checkout'
    panic problem 403, 'Choose a customer.' if me is 'Ren'
    lines = []
    total = 0
    forEvery item, index in db.products
      qty = db.carts[me][index]
      if qty > 0
        lines.push {name:item.name, cents:item.cents, qty}
        total += item.cents * qty
    panic problem 400, 'Cart empty.' unless total
    panic problem 409, 'Price changed. Refresh before buying.' unless String(total) is take('expected')
    id = db.orders.length + 1
    db.orders.unshift {id, buyer:me, lines, total}
    db.carts[me] = [0,0]
    return 'Practice order placed.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Build a cart and a receipt

Keep money in cents until the last inch of the trip, where money formats it for the reader. The seller and shopper render the same order object. Look at the condition that decides which records each person sees.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  money: (cents) -> '$' + (cents / 100).toFixed(2)

  product: (item, quantity, seller) ->
    name = item.name
    div '.card', =>
      p '.tag', 'Independent editions'
      h2 name
      strong @money item.cents
      if seller
        @compose 'Set price', 'price', (=>
          @field 'New price in cents', 'cents', {type:'number', min:1, max:99999}
        ), {name}
      otherwise
        div '.row', =>
          @act "Add #{name}", 'add', {name}
          span "× #{quantity}"
          @act 'Remove', 'remove', {name} if quantity

  screen: (data, me, route) ->
    seller = me is 'Ren'
    p '.tag', 'Ren runs the shop · practice only · no payments'
    div '.tiles', =>
      forEvery item, index in data.products
        @product item, data.cart[index], seller
    unless seller
      total = 0
      forEvery item, index in data.products
        total += item.cents * data.cart[index]
      div '.row', =>
        strong "Cart · #{@money(total)}"
        @act 'Place practice order', 'checkout', {expected:String(total)} if total
    h2 if seller then 'Incoming orders' otherwise 'Your receipts'
    forEvery order in data.orders
      div '.paper', {key:order.id}, =>
        p '.tag', "Order #{order.id} / #{order.buyer}"
        forEvery line in order.lines
          p "#{line.qty} × #{line.name} at #{@money(line.cents)}"
        h2 "Total #{@money(order.total)}"

mount Lesson, document.querySelector('#app')
```

## 4 · Raise the price after a sale

Run `npm start` and reopen [the app](http://127.0.0.1:4620/). Click Refresh in another tab to fetch a change.

**On-screen proof** — Place a two-item practice order. Match the total on the receipt to the seller’s order.

Open Ren as seller and Kai as shopper. Add Zine twice, remove one and add Print once. The cart reads $20.50. Place practice order and refresh Ren. Compare both totals and the order number. Try Sol to check that Kai’s receipt stays off another buyer’s screen.

**Try this next** — Change a product price after checkout and reopen yesterday’s order.

![Tiny Press · proof](images/proof.png)

![Tiny Press · receipt](images/receipt.png)

## 5 · Protect the old receipt

**Change tomorrow’s price without changing yesterday’s receipt.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

As Ren set the zine’s price to 900 cents. Refresh Kai’s tab. The shelf reads $9.00. Order 1 still lists $8.50 and totals $20.50. Check the push into lines. Saving just the product name and looking up today’s price on display would rewrite history.

</details>

## 6 · Check what the next buyer sees

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  waitForIt send kai, 'add', {name:'Zine'}
  waitForIt send kai, 'add', {name:'Print'}
  waitForIt send kai, 'checkout', {expected:'2'}, 409
  waitForIt send kai, 'checkout', {expected:'2050'}
  waitForIt send kai, 'checkout', {expected:'2050'}, 400
  waitForIt send sol, 'price', {name:'Zine',cents:'900'}, 403
  waitForIt send ren, 'price', {name:'Zine',cents:'900'}
  seller = waitForIt read ren
  buyer = waitForIt read kai
  other = waitForIt read sol
  assert.deepEqual buyer.orders, seller.orders
  assert.equal buyer.orders[0].total, 2050
  assert.equal buyer.orders[0].lines[0].cents, 850
  assert.equal buyer.products[0].cents, 900
  assert.equal other.orders.length, 0
  present 'One checkout. Two views. The old price survives a change.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4720 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4720/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
