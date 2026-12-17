# Last Crumb

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 23 · Build a Recipe Finder in MambaScript**

**What can I cook if I’m missing just one ingredient?**

It’s Sunday. Two eggs, the heel of a loaf and a very optimistic jar of mustard. If you search for “eggs bread,” should French toast disappear just because you forgot the milk? Give dinner a second shelf for the almosts.

![Last Crumb in the browser](images/open.png)

## 01 / Set up the workshop

Choose what’s in your fridge and search a small recipe collection. See what you can cook now and what’s one ingredient away.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4623/](http://127.0.0.1:4623/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Write the menu

Read each row as a tiny contract. The title is what we search. The list contains the distinct ingredients this recipe needs. Keep quantities out of this first experiment.

Create **src/rules.mamba**.

~~~mamba
menu = [
  {title:'Egg toast', needs:['eggs','bread'], how:'Top toasted bread with a cooked egg.'}
  {title:'French toast', needs:['eggs','bread','milk'], how:'Dip bread in beaten eggs and milk. Cook on both sides.'}
  {title:'Tomato melt', needs:['bread','tomato','cheese'], how:'Layer sliced tomato and cheese on bread. Toast until melted.'}
  {title:'Cheese omelet', needs:['eggs','cheese'], how:'Fold grated cheese into a cooked egg omelet.'}
  {title:'Berry shake', needs:['milk','berries'], how:'Blend the berries and milk until smooth.'}
]

key = (word) -> word.trim().toLowerCase()
~~~

## 03 / Count what’s absent

Imagine putting a finger on each ingredient in the recipe. Lift it when you see the item in the pantry. The fingers still down form the difference between two sets. Filtering in the other direction would instead show groceries you don’t need. A large gap stays off both shelves.

Append to **src/rules.mamba**.

~~~mamba
shelf = (pantry, query = '') ->
  stock = make Set pantry.map(key)
  cards = []
  forEvery dish in menu
    continue unless key(dish.title).includes key(query)
    gaps = dish.needs.filter (item) -> not stock.has key(item)
    if gaps.length <= 1
      cards.push {dish, gaps}
  cards.sort (a,b) -> a.gaps.length - b.gaps.length

share {menu, shelf}
~~~

## 04 / Check the shelves

Limit the test to toast so a perfectly good omelet doesn’t change the expected count. A repeated item does nothing. A differently spelled milk still counts.

Replace the contents of **test.mamba**.

~~~mamba
grab assert from 'node:assert/strict'
grab {shelf} from './src/rules.mamba'

assert.deepEqual shelf([]), []
rows = shelf ['eggs','bread','bread'], ' TOAST '
assert.equal rows.length, 2
assert.equal rows[0].dish.title, 'Egg toast'
assert.deepEqual rows[0].gaps, []
assert.deepEqual rows[1].gaps, ['milk']
full = shelf ['eggs','bread','Milk'], 'French'
assert.deepEqual full[0].gaps, []
assert.deepEqual shelf(['eggs','bread'], 'pasta'), []
present 'Two kinds of toast. One missing milk.'
~~~

Run `npm test`. Expect **Two kinds of toast. One missing milk.** Notice the repeated bread entry. Your pantry can answer “Do I have bread?” A second click on bread cannot stand in for a missing ingredient.

## 05 / Stock the pantry

Build our buttons from the menu. With flatMap, every recipe contributes its ingredients to one long list. Set keeps the first occurrence of each. Clicking a chip returns a new list so the old selection is easy to reason about.

Replace the contents of **src/app.mamba**.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {section, div, p, h2, input, label, button, span} from '@codecomeup/kofu/view'
grab {menu, shelf} from './rules.js'

items = Array.from make Set(menu.flatMap (dish) -> dish.needs)

blueprint Pantry inheritsFrom Komponent
  state: -> {stock: [], query: ''}

  toggle: (item) ->
    stock = @state.stock
    if stock.includes item
      stock = stock.filter (word) -> word isnt item
    otherwise
      stock = stock.concat item
    @setState {stock}
~~~

## 06 / Print a card for every match

Stay inside the blueprint until the final mount. Notice how we hand each chip its own item in a callback. The input event updates only the search text, so the pantry survives a title search.

Append to **src/app.mamba**.

~~~mamba
  present: ->
    stock = @state.stock
    query = @state.query
    cards = shelf stock, query
    section =>
      div '.row', =>
        h2 'In my fridge'
        button '.light', {onclick: => @setState {stock: []}}, 'Reset pantry'
      div '.buttons', =>
        items.forEach (item) =>
          button {'aria-pressed': String(stock.includes(item)), onclick: => @toggle item}, item
      label =>
        span 'Search by title'
        input {type:'search', placeholder:'Try toast', oninput: (e) => @setState {query:e.target.value}}
      p {role:'status'}, "#{cards.length} matches · Ready first"
      unless cards.length
        p 'Pick an ingredient or try a shorter search.'
      div '.grid', =>
        forEvery card in cards
          {dish, gaps} = card
          style = if gaps.length then 'card stack' otherwise 'card hot stack'
          div {className:style}, =>
            span '.eyebrow', if gaps.length then "Missing #{gaps[0]}" otherwise 'Cook now'
            h2 dish.title
            p dish.needs.join ' · '
            p dish.how

mount Pantry, document.querySelector('#app')
~~~

## 07 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4623/](http://127.0.0.1:4623/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Give the app eggs and bread. Show one recipe you can make and one missing milk.

1. Press **eggs** and **bread**. Leave the remaining chips alone. Read the first two cards out loud. Egg toast has no gaps. French toast needs milk.
2. Type **toast** into Search. Both remain. Add **milk**. French toast changes from **Missing milk** to **Cook now**. Both recipes have zero gaps, so the tie keeps Egg toast first. Can you explain why adding milk changed the label without changing the order?
3. Search for **pasta**. The empty state should tell you what to change. Clear Search and press **Reset pantry**.

![Last Crumb after the demonstration](images/proof.png)

## 08 / Take another pass

**Handle “Milk” and “milk” as one ingredient.**

For an exact-match pantry, the wrong capitalization can cost you dinner. Try replacing the first line inside `shelf` with `stock = make Set pantry`. Run `npm test`. The only milk in the test pantry is capitalized, so the test now reports an unexpected gap of `milk`. Restore `stock = make Set pantry.map(key)` and keep `key(item)` inside the filter. Both sides now trim whitespace and fold case before comparison. Two spellings collapse into one membership test. This still treats “egg” and “eggs” as different words.

## 09 / Reset and rehearse the release

Clear Search and press **Reset pantry**, or reload. The recipe collection lives in the source file and the selection lives in memory.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4623/](http://127.0.0.1:4623/) in a fresh browser context and repeat the proof. The deployable files are public/index.html, public/style.css and public/app.js. The local server serves exactly that directory. Keep the relative paths intact. Finish with **Ctrl+C**. Nothing needs to leave loopback.
