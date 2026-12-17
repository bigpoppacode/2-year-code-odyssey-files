# Ink Ledger

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 38 · Build an Invoice Generator in MambaScript**

**How much is still owed after a partial payment?**

The client remembers paying forty. You remember working two hours at fifty. You both agree on the facts. Before revealing the balance, ask somebody to point at the one line on the paper that reconciles those memories.

![Ink Ledger in the browser](images/open.png)

## 01 / Set up the workshop

Save a client, add billable hours and produce a printable invoice. Record payment and see what’s still outstanding.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4638/](http://127.0.0.1:4638/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Choose one unit for arithmetic

Store 12.50 as 1250. Split the string at the decimal point and pad a single fractional digit on the right. Limit the exercise to positive amounts and whole hours. A price with three decimal places needs a decision from the user.

Create **src/rules.mamba**.

~~~mamba
fresh = -> {client:'', lines:[], paid:0}

cents = (text) ->
  unless /^\d{1,6}(\.\d{1,2})?$/.test text
    panic make Error 'Use up to six digits and two decimal places.'
  [whole, part] = text.split '.'
  amount = Number(whole) * 100 + Number((part or '').padEnd(2,'0'))
  panic make Error 'Use a positive amount.' unless amount > 0
  amount

money = (amount) -> '$' + (amount / 100).toFixed(2)
~~~

## 03 / Keep one source for the balance

Walk an empty invoice through reduce. Its initial sum is zero. Each line contributes quantity times rate. We can derive the amount due whenever we display or validate it.

Append to **src/rules.mamba**.

~~~mamba
total = (bill) ->
  bill.lines.reduce ((sum, line) -> sum + line.hours * line.rate), 0

balance = (bill) -> total(bill) - bill.paid

addLine = (bill, task, hours, price) ->
  unless task.trim() and Number.isInteger(hours) and 1 <= hours <= 999
    panic make Error 'Name the work and enter 1–999 whole hours.'
  line = {task:task.trim(), hours, rate:cents(price)}
  Object.assign {}, bill, {lines:bill.lines.concat(line)}

pay = (bill, text) ->
  amount = cents text
  if amount > balance bill
    panic make Error 'Payment exceeds the outstanding balance.'
  Object.assign {}, bill, {paid:bill.paid + amount}

share {fresh, cents, money, total, balance, addLine, pay}
~~~

## 04 / Follow the forty dollars

Force the optional second line through the same path as the first one. A failed payment should leave the original draft untouched.

Replace the contents of **test.mamba**.

~~~mamba
grab assert from 'node:assert/strict'
grab {fresh, cents, money, total, balance, addLine, pay} from './src/rules.mamba'

bill = addLine fresh(), 'Layout', 2, '50'
paid = pay bill, '40'
assert.equal total(paid), 10000
assert.equal money(balance(paid)), '$60.00'
assert.throws (-> pay paid, '60.01')
assert.equal balance(pay(paid,'60')), 0
second = addLine paid, 'Proofread', 1, '12.5'
assert.equal balance(second), 7250
assert.equal bill.paid, 0
assert.throws (-> cents '0.001')
assert.throws (-> cents '-50')
present 'Partial, full and excessive payments checked.'
~~~

Run `npm test`. Expect **Partial, full and excessive payments checked.** Read the last assertion again. The original bill must still describe the moment before anyone paid. A mutation would change that history.

## 05 / Save only a successful change

Each form submits a small command. Compute the next draft first and save it before repainting. If browser storage refuses a write, the old draft remains visible.

Replace the contents of **src/app.mamba**.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {section, div, h2, p, strong, span, input, form, label, button} from '@codecomeup/kofu/view'
grab {fresh, money, total, balance, addLine, pay} from './rules.js'

key = 'ink-ledger-v1'
field = (name) ->
  label =>
    span name
    input {name, required:yes, maxlength:48}

blueprint Ledger inheritsFrom Komponent
  state: ->
    attempt
      return {bill:JSON.parse(localStorage.getItem(key)) or fresh(), note:''}
    onFail
      {bill:fresh(), note:'Check local storage access.'}

  save: (next) ->
    attempt
      bill = next @state.bill
      localStorage.setItem key, JSON.stringify(bill)
      @setState {bill, note:'Draft saved on this device.'}
    onFail issue
      @setState {note:issue.message}

  submit: (event) =>
    event.preventDefault()
    data = make FormData event.target
    @save (bill) ->
      if data.has 'Client'
        client = data.get('Client').trim()
        panic make Error 'Enter a client.' unless client
        return Object.assign {}, bill, {client}
      if data.has 'Payment'
        return pay bill, data.get('Payment')
      addLine bill, data.get('Work'), Number(data.get('Hours')), data.get('Rate')
~~~

## 06 / Give the paper a clean view

The starter print rule hides the controls and leaves the same numbers that were on screen. Compare the arguments to money in the last three rows. Paid is a stored fact, while billed and due are calculations.

Append to **src/app.mamba**.

~~~mamba
  present: ->
    bill = @state.bill
    section =>
      div '.controls.stack', =>
        unless bill.client
          form {onsubmit:@submit}, =>
            field 'Client'
            button 'Save client'
        if bill.client
          form {onsubmit:@submit}, =>
            div '.grid', =>
              field 'Work'
              field 'Hours'
              field 'Rate'
            button 'Add line'
          form {onsubmit:@submit}, =>
            field 'Payment'
            button 'Record payment'
        p {role:'status'}, @state.note
      h2 "Invoice · #{bill.client or 'No client yet'}"
      forEvery line in bill.lines
        div '.row', =>
          span line.task
          span "#{line.hours} h × #{money(line.rate)}"
          strong money(line.hours * line.rate)
      p "Billed   #{money(total(bill))}"
      p "Paid   #{money(bill.paid)}"
      strong '.highlight', "Balance due   #{money(balance(bill))}"
      div '.controls.row', =>
        button {onclick: -> window.print()}, 'Print invoice'
        button '.light', {onclick: => @save fresh}, 'New invoice'

mount Ledger, document.querySelector('#app')
~~~

## 07 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4638/](http://127.0.0.1:4638/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Bill two hours at $50, record $40 paid and show the $60 balance in print preview.

1. Enter **Plum Studio** and press **Save client**. Reload to prove the client survived. Add **Layout**, **2** hours at **50**. Read the $100.00 total.
2. Record **40**. Press **Print invoice**. Check $100.00 billed, $40.00 paid and **$60.00** due in print preview. Cancel the dialog. The image below uses the browser’s print styles.
3. Try a payment of **60.01**. The app should reject it and keep the original balance.

![Ink Ledger after the demonstration](images/proof.png)

## 08 / Take another pass

**Add an optional second line item.**

Add **Proofread**, 1 hour at **12.50** to the same invoice. The same append operation now supplies another row to the reduction. The total rises to $112.50, the balance to $72.50. The stored payment stays $40.00. Delete neither the first row nor the payment to add this optional item.

## 09 / Reset and rehearse the release

Press **New invoice** to clear the local practice record. Use an isolated browser profile. This workshop keeps one draft per origin and assumes one editing tab.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4638/](http://127.0.0.1:4638/) in a fresh browser context and repeat the proof. The deployable files are public/index.html, public/style.css and public/app.js. The local server serves exactly that directory. Keep the relative paths intact. Finish with **Ctrl+C**. Nothing needs to leave loopback.
