# Double Take

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

> **Two ways in.** For the full exercise, follow section 00 from an empty directory. To use the prepared workspace, read 00.1, then run the commands below from this guide’s folder. Use a fresh destination. This replaces the setup in 00.2 and 00.3.
>
> ~~~bash
> cp -R starter double-take
> cd double-take
> npm ci
> npm test && npm run build && npm start
> ~~~
>
> Visit http://127.0.0.1:4445/ and press **Make a prediction**. Stop with Ctrl+C. Start section 01 from inside `double-take`. When a step says to create a file that already exists, replace the starter contents completely. Keep any code the guide tells you to append. The starter test only checks the installation.

**Code Come Up · Build 11 · Build a Memory Card Game in MambaScript and Kofu**

I’ve found a Sun. I know exactly where I can get another one.

![Card 1 is a Sun. The other eleven cards are face down. Both counters read zero.](images/sun.png)

Right there. Under my finger.

**What happens if I tap the same card twice?**

## 00 / Set the table

### 00.1 / Try the question

To try the puzzle, run **completed/** using the instructions in the root README. Press **Practice** and flip **1**. Or study the picture above. Write down the score you expect after another tap on the same Sun. Test your prediction in 04.

Take two scraps of paper and draw a Sun on each. Write 1 on the back of one and 8 on the other. Ask someone to hand you both Suns. They can’t hand you the same piece of paper twice. How do you explain that to a computer?

We’ll give each card a permanent ID, teach the game when to ignore a tap and make a wrong guess stay visible just long enough to learn from it. Then we’ll publish the game as three files. One player, one browser, no account.

### 00.2 / Make an empty project

Use Bash, an editor, a current browser and an internet connection for the install. I used Node.js 24.13.0 and npm 11.6.2 on Linux. You’ll also need Python 3 to check the files before deployment. Leave local ports 4445 and 4446 free.

~~~bash
node --version
npm --version
python3 --version
~~~

Start in a folder that doesn’t already contain `double-take`. Stop at the first error. The commands joined by `&&` run in order while each one succeeds.

~~~bash
mkdir double-take &&
cd double-take &&
npm init -y &&
npm install --save-exact mambascript@2.0.4 @codecomeup/kofu@2.0.4 esbuild@0.25.12 &&
mkdir src public &&
printf 'node_modules/\nbuild/\npublic/app.js\n' > .gitignore
~~~

Stay in `double-take` for all local commands. Open that folder in your editor. See `src`, `public`, `package.json` and `package-lock.json`? Keep the lockfile so a second machine can install the same packages with `npm ci`.

### 00.3 / Give the terminal three jobs

~~~bash
npm pkg set 'scripts.test=mamba --strict test.mamba' 'scripts.build=mamba --strict -c --esm src/game.mamba src/app.mamba -o build && esbuild build/app.js --bundle --minify --outfile=public/app.js' 'scripts.start=esbuild --servedir=public --serve=127.0.0.1:4445'
npm pkg get scripts
~~~

Look for `test`, `build` and `start`. Test runs our rules directly. Build checks the MambaScript, writes JavaScript modules under `build` and bundles the browser code into `public/app.js`. Start serves the last build. After a MambaScript edit, stop the server with **Ctrl+C**, build again, start again and refresh.

**Running the solution?** Copy **completed/** into a fresh directory. From the folder containing `package.json`, run `npm ci && npm test && npm run build && npm start`. Jump to section 04. For the full writing exercise, keep the solution closed and start with 00.2.

## 01 / Deal twelve cards

### 01.1 / Decide what the number means

Imagine shuffling your two paper Suns into a deck. One lands third and one seventh. Does the shuffle change which Sun you wrote 8 on?

![After a shuffle, slot 3 holds Sun ID 1 and slot 7 holds Sun ID 8. The matching test compares faces after checking IDs.](images/identity.svg)

A **slot** tells the player where to tap. An **ID** tells the program which card was tapped. A **face** tells us whether two different cards match. Practice makes the slot and ID agree. Shuffle will expose any code that quietly depends on that coincidence.

### 01.2 / Make a fresh deck

Create **src/game.mamba**. Use two spaces per indentation level. Append the next three listings to this same file in order, leaving a blank line between them. Save the whole file before running anything.

~~~mamba
faces = [
  'Sun', 'Moon', 'Drop', 'Bloom',
  'Drop', 'Bolt', 'Peak', 'Sun',
  'Peak', 'Moon', 'Bloom', 'Bolt'
]

# Deal fresh cards. Only the order changes in a shuffle.
deal = (mixed, random = Math.random) ->
  cards = faces.map (face, i) -> {id: i + 1, face}
  if mixed
    end = cards.length - 1
    while end > 0
      pick = Math.floor(random() * (end + 1))
      saved = cards[end]
      cards[end] = cards[pick]
      cards[pick] = saved
      end -= 1
  {cards, mixed, up: [], found: [], turns: 0}
~~~

`map` gives us each face and its zero-based index. The first Sun gets ID 1. The other gets ID 8. Every deal allocates new objects and two empty lists. The temporary list `up` is what you’re studying. The permanent list `found` is what you’ve earned in this round.

Trace the first swap with `end = 11`. Multiply a random fraction by 12. Since the fraction can be zero but never reaches one, the result ranges from zero to just under 12. Rounding down gives an index from 0 through 11. Swap that card into slot 12 and leave that slot alone from now on. This is a Fisher–Yates shuffle. A card can land right back where it started.

### 01.3 / Refuse the impossible moves

Append to **src/game.mamba**.

~~~mamba
# One card has an identity. Two cards can share a face.
flip = (round, id) ->
  {cards, up, found, turns} = round
  return round if up.length is 2
  return round if found.includes(id) or up.includes(id)
  card = cards.find (item) -> item.id is id
  return round unless card
  if up.length is 0
    return Object.assign {}, round, {up: [id]}
~~~

A two-card miss locks the table. A found card can’t score again. The first card can’t be its own partner. A made-up ID gets you nowhere. Each refusal returns the exact same object. The screen can use that fact to distinguish a rejected tap from a move.

`Object.assign {}, round, {up: [id]}` makes a new outer object. It reuses the deck and replaces just the temporary list. We won’t push into any list an older round still uses.

### 01.4 / Spend one turn

Append **inside flip**. Keep the two spaces before `first`. The only path left here has exactly one temporary card and a different, valid second card.

~~~mamba
  # A different second card spends one turn.
  first = cards.find (item) -> item.id is up[0]
  pair = [first.id, id]
  turns += 1
  if first.face is card.face
    return Object.assign {}, round, {up: [], found: found.concat(pair), turns}
  Object.assign {}, round, {up: pair, turns}
~~~

Read this as a scorekeeper. The second card pays for the turn whether you’re right or wrong. A match moves both IDs to `found`. A miss keeps both in `up`. The face check alone would have let one Sun win twice.

![One first flip costs nothing. The second distinct card spends one turn. Matching cards stay found. A miss locks the board.](images/lock.svg)

### 01.5 / Leave time out of the rules

Append at the **left margin** in **src/game.mamba**.

~~~mamba
# Only a miss leaves two temporary cards face up.
hide = (round) ->
  return round unless round.up.length is 2
  Object.assign {}, round, {up: []}

won = (round) -> round.found.length is round.cards.length

share {deal, flip, hide, won}
~~~

`hide` answers “what should change when time runs out?” We’ll put the actual clock on the screen. That separation lets us test a whole game without waiting between guesses. `won` counts individual cards, so the finish line is twelve.

## 02 / Try to cheat

### 02.1 / Hand yourself the same Sun

Create **test.mamba** beside `package.json`. Use the source file’s `.mamba` ending here because the test runner reads the source directly.

~~~mamba
grab assert from 'node:assert/strict'
grab {deal, flip, hide, won} from './src/game.mamba'

# One piece of cardboard cannot be a pair.
start = deal no
one = flip start, 1
assert.deepEqual one.up, [1]
assert.deepEqual flip(one, 1).found, []
assert.equal flip(one, 1), one
assert.equal one.turns, 0
assert.deepEqual start.up, []
assert.equal flip(one, 99), one
pair = flip one, 8
assert.deepEqual pair.found, [1,8]
assert.equal pair.turns, 1
assert.equal flip(pair, 1), pair
present 'Two different Suns make one pair.'
~~~

~~~bash
npm test
~~~

Look for **Two different Suns make one pair.** Now deliberately remove only ` or up.includes(id)` from the guard in `flip`. Save and run `npm test` again. The failing comparison should show `[1, 1]` where the test expected `[]`. There’s your cheating player.

Undo that edit. Save and rerun `npm test`. Get the message back before continuing.

### 02.2 / Sneak in a third flip

Append to **test.mamba**. The Sun at 1 and Moon at 2 are exposed. You remember there’s another Sun at 8. Can you switch your answer before the Moon disappears?

~~~mamba
# A third click must leave the miss alone.
miss = flip one, 2
assert.deepEqual miss.up, [1,2]
assert.equal miss.turns, 1
assert.deepEqual flip(miss, 8).up, [1,2]
assert.equal flip(miss, 8), miss
assert.equal hide(one), one
again = hide miss
assert.deepEqual again.up, []
assert.equal again.turns, 1
assert.deepEqual miss.up, [1,2]
present 'The lock lasts until hide.'
~~~

~~~bash
npm test
~~~

Expect **The lock lasts until hide.** Temporarily comment out `return round if up.length is 2` by placing `# ` before `return`. Save and run `npm test`. The extra Sun matches card 1 and clears the temporary list. The test expected `[1, 2]` and got `[]`. Remove the comment marker and run the tests again.

You just solved the viewer challenge in the rules. Even if someone forgets to disable a button, a third card can’t steal a turn.

### 02.3 / Finish with a miss on the books

Append to **test.mamba**. Start from `again`, the board after that first miss.

~~~mamba
# Finish after one miss.
result = again
forEvery id in [1,8,2,10,3,5,4,11,6,12,7,9]
  assert.equal won(result), no
  result = flip result, id
assert.equal won(result), yes
assert.equal result.turns, 7
assert.equal flip(result, 2), result
present 'Six pairs in seven turns.'
~~~

Run `npm test`. Expect **Six pairs in seven turns.** Why test `won` *before* every flip? A game that declared victory after finding only six individual cards would still say “yes” at the end.

### 02.4 / Test a shuffle you can predict

Append to **test.mamba**.

~~~mamba
# A predictable shuffle makes the old slot numbers useless.
mixed = deal yes, (-> 0)
ids = mixed.cards.map (card) -> card.id
assert.deepEqual ids, [2,3,4,5,6,7,8,9,10,11,12,1]
forEvery card in mixed.cards
  assert.equal card.face, start.cards[card.id - 1].face
  twins = mixed.cards.filter (item) -> item.face is card.face
  assert.equal twins.length, 2
assert.deepEqual flip(flip(mixed, 8), 1).found, [8,1]
present 'Shuffling moves both the face and its ID.'
~~~

~~~bash
npm test
~~~

The fourth line should say **Shuffling moves both the face and its ID.** Passing `(-> 0)` always picks the first remaining card. With three cards you’d go from `[1,2,3]` to `[3,2,1]` to `[2,3,1]`. Try it with scraps. The test checks that predictable rotation and the face attached to every ID. It doesn’t measure randomness.

## 03 / Put the cards under your fingers

### 03.1 / Give Kofu somewhere to draw

Create **public/index.html**.

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Double Take · Code Come Up</title>
  <link rel="icon" href="data:,">
  <link rel="stylesheet" href="./style.css">
  <script src="./app.js" defer></script>
</head>
<body>
  <div id="app"></div>
</body>
</html>
~~~

The deferred script runs after the browser has parsed the page. Kofu will put the entire game inside `#app`. Only this page, a stylesheet and a bundle will travel to the web server.

### 03.2 / Decide what survives a new deal

Create **src/app.mamba**. Keep adding the next four listings in order with a blank line between them. Here `./game.js` is correct. The browser build connects the two **compiled** modules.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, p, span, strong, button} from '@codecomeup/kofu/view'
grab {deal, flip, hide, won} from './game.js'

pause = (ms) -> make Promise (resolve) -> setTimeout resolve, ms

blueprint DoubleTake inheritsFrom Komponent
  state: -> {round: deal(no), best: 0, note: 'Pick any card.'}

  restart: (mixed) ->
    @setState {round: deal(mixed), note: 'Pick any card.'}
~~~

`state` supplies the component’s starting values. `@` means this component. `@setState` merges the fields we pass, so restarting changes the round and the message while leaving the best shuffled score alone. Reloading creates a fresh component and clears that record.

`pause` creates a promise. The timer calls `resolve` when the wait is over. We’ll use it exactly once per miss.

### 03.3 / Read a move before writing the score

Append inside **DoubleTake** at the same indentation as `restart`.

~~~mamba
  # Show each change before waiting for the next one.
  tap: (id) ->
    old = @state.round
    next = flip old, id
    if next is old
      if old.up.length is 1 and old.up[0] is id
        @setState {note: 'Same card. Pick another.'}
      return
    best = @state.best
    note = 'Find its twin.'
    if won next
      note = "All six pairs in #{next.turns} turns!"
      if next.mixed and (best is 0 or next.turns < best)
        best = next.turns
    else if next.up.length is 0
      note = 'A pair! Keep going.'
    else if next.up.length is 2
      note = 'Miss. Remember these two.'
    @setState {round: next, note, best}
~~~

The round remembers the cards. The note speaks to the player. Tapping the same card twice can change the note while leaving the round untouched. A score of zero means nobody has finished a shuffled game yet. After that, a smaller number wins.

### 03.4 / Catch a timer from the previous game

Append **inside tap**, directly below `@setState {round: next, note, best}`. The `if` begins four spaces in.

~~~mamba
    # A new deal can arrive during this pause.
    if next.up.length is 2
      waitForIt pause 1200
      if @state.round is next
        @setState {round: hide(next), note: 'Try another pair.'}
~~~

`waitForIt` suspends this one invocation of `tap`. The player can still press Practice and start another game. Suppose they do exactly that.

![Round A misses, the player starts B and reveals Bloom, then A wakes at 1,200 ms. Its update is discarded.](images/clock.svg)

`next` is the object that owned the miss. The new deal is another object, even when every card sits in the same place. Only the owner gets to clear its two cards. You’ll try to break this in 04.4.

### 03.5 / Keep the names of hidden cards secret

Append inside **DoubleTake**, starting at two spaces again.

~~~mamba
  # Say where a card is. Reveal its face only when visible.
  tile: (card, position, round) ->
    found = round.found.includes card.id
    visible = found or round.up.includes(card.id)
    face = if visible then card.face otherwise 'Hidden'
    marker = if found then ' found' otherwise ''
    attrs =
      className: "tile #{face}#{marker}"
      'aria-label': "Card #{position}, #{face}#{marker}"
      disabled: found or round.up.length is 2
      onclick: => @tap card.id
    button attrs, =>
      span '.number', String position
      span {className: 'shape', 'aria-hidden': 'true'}
      if visible
        span '.caption', face
      if found
        span '.tick', '✓'
~~~

The player sees a position. The click handler captures the permanent ID. The `=>` arrow keeps `@` pointing to the component when the button calls us later. A screen reader hears “Card 1, Hidden” until that card is exposed. This is a local game, so anyone inspecting its source can still see the deck.

The empty symbol needs an attributes object. A lone string like `span '.shape'` would literally print “.shape” on the cards. Visible captions let people match by name even when two colors look alike.

### 03.6 / Lay out the table

Append the rest of **src/app.mamba**. Keep `mount` at the left margin.

~~~mamba
  # Read the board in the same order a player sees it.
  stat: (label, value) ->
    div =>
      span label
      strong String value

  present: ->
    round = @state.round
    main =>
      header =>
        span 'CODE COME UP  /  11'
        span 'MEMORY GAME'
      h1 'Double Take'
      div '.stats', =>
        @stat 'Pairs', "#{round.found.length / 2} / 6"
        @stat 'Turns', round.turns
        @stat 'Shuffle best', @state.best or '—'
      p '.status', {role: 'status'}, @state.note
      div '.board', =>
        round.cards.forEach (card, i) => @tile card, i + 1, round
      div '.actions', =>
        button {'aria-pressed': not round.mixed, onclick: => @restart no}, 'Practice'
        button {'aria-pressed': round.mixed, onclick: => @restart yes}, 'Shuffle'
      p '.hint', 'Practice repeats the layout. Shuffle deals again.'

mount DoubleTake, document.querySelector('#app')
~~~

`present` reads state and describes the screen. The first card in the array appears in position 1. The status region announces guesses. Both deal buttons stay outside the locked board so you can always restart.

### 03.7 / Print the backs and faces

Create **public/style.css**. The four columns follow the order in `round.cards`. The `.shape` inside each button changes silhouette with the face class. The two classes on a matched Sun are `Sun` and `found` in addition to `tile`.

~~~css
* { box-sizing: border-box }
:root { --ink:#192642; --paper:#fff9e8; --blue:#2846bc; --gold:#ffcb40 }
body {
  margin:0; background:#f5eedc; color:var(--ink);
  font:16px Arial,sans-serif;
  background-image:radial-gradient(#dfd6be 1px,transparent 1px);
  background-size:14px 14px;
}
main { width:min(92%,520px); margin:0 auto; padding:22px 0; text-align:center }
header,.stats,.actions { display:flex; justify-content:space-between }
header,.stats span,.caption,.number { font:bold 12px monospace; letter-spacing:.08em }
header { border-block:2px solid; padding:7px 0 }
h1 {
  margin:6px 0 12px; font:bold italic clamp(40px,11vw,68px)/1 Georgia,serif;
  letter-spacing:-.065em; text-shadow:2px 3px var(--gold);
}
.stats { padding:8px 0; background:var(--ink); color:var(--paper); border-radius:12px }
.stats div { flex:1 }
.stats div + div { border-left:1px solid #64708a }
.stats span { text-transform:uppercase; color:var(--gold); font-size:clamp(10px,2.4vw,12px) }
strong { display:block; font-size:23px }
.status { margin:13px 0; font-weight:bold }
.board { display:grid; grid-template-columns:repeat(4,1fr); gap:10px }
button {
  font:inherit; cursor:pointer; background:var(--paper); color:inherit;
  border:2px solid var(--ink); border-radius:12px; box-shadow:0 3px var(--ink);
}
button:disabled { cursor:default; opacity:1 }
button:enabled:hover { transform:translateY(-2px) }
button:focus-visible { outline:3px solid #d93a00; outline-offset:2px }
.tile {
  position:relative; height:clamp(88px,21vw,120px); display:grid;
  place-items:center; padding:0; container-type:inline-size;
}
.number,.tick,.caption { position:absolute }
.number { top:6px; left:7px }
.tick { top:3px; right:6px; font-weight:bold }
.caption { bottom:6px; text-transform:uppercase; font-size:11px }
.found { background:#cdf1d8 }
.Hidden { color:white; background:var(--blue) }
.Hidden::before { content:''; position:absolute; inset:4px; border:1px solid #7188ed; border-radius:7px }
.Hidden .number { top:8px; left:10px }
.shape { width:min(42cqw,48px); aspect-ratio:1; background:#ff704f }
.Hidden .shape {
  border:3px double var(--paper); background:var(--gold);
  transform:rotate(45deg) scale(.65); box-shadow:inset 0 0 0 6px var(--blue);
}
.Sun .shape { border-radius:50%; background:#ffae16; border:4px solid #da5900 }
.Moon .shape { border-radius:50%; background:#6447c0; clip-path:polygon(0 0,60% 0,37% 27%,37% 56%,64% 73%,100% 65%,100% 100%,0 100%) }
.Drop .shape { background:#1382bc; border-radius:0 60% 60%; transform:rotate(45deg) scale(.78) }
.Bloom .shape { background:#e84576; border-radius:50%; transform:scale(.54); box-shadow:0 -1.18em #e84576,0 1.18em #e84576,1.18em 0 #e84576,-1.18em 0 #e84576 }
.Bolt .shape { clip-path:polygon(52% 0,94% 0,63% 39%,94% 39%,15% 100%,34% 56%,9% 56%) }
.Peak .shape { background:#087664; clip-path:polygon(0 95%,50% 5%,100% 95%) }
.actions { margin-top:20px; gap:12px }
.actions button { flex:1; padding:11px; font-weight:bold }
.actions [aria-pressed=true] { background:var(--gold) }
.hint { font-size:14px; margin:16px 0 0 }
~~~

~~~bash
npm test && npm run build && npm start
~~~

Open [127.0.0.1:4445](http://127.0.0.1:4445/). Leave the terminal running. Look for four columns, three rows, twelve gold diamonds and a dash for Shuffle best. A blank page usually means the browser couldn’t load `app.js`. Check the first build error and the path of the script in the HTML.

![Practice begins with twelve hidden cards and zero turns.](images/open.png)

## 04 / Play the opening for real

### 04.1 / Tap the Sun twice

Press **Practice** to deal. Tap **1**. Ask the opening question. Tap **1** again.

![One Sun showing after a repeated tap. The score is still zero and the message says Same card. Pick another.](images/twice.png)

One Sun. Zero turns. Try **8**. The two Suns turn mint green, gain check marks and stay visible. The score should read **1 / 6** in **1** turn. Pressing a found card changes nothing.

![Cards 1 and 8 show the two Suns with check marks.](images/pair.png)

### 04.2 / Beat the clock

Keep the Suns. Tap **2**, then **3** and immediately try **10**. Make sure you can reach all three cards quickly. A Moon and a Drop should stay on screen for about 1.2 seconds. The Moon at 10 stays hidden.

![A Moon and a Drop are visible beside the two matched Suns. Turn count is two.](images/miss.png)

Wait for the other two cards to turn over. The Suns survive the cleanup. The missed turn stays on the scoreboard.

![Only the matched Suns remain face up. The counter still says two turns.](images/hidden.png)

### 04.3 / Finish in seven

Keep playing from that board. Read each line left to right.

| Tap | Find | Running turns |
|---|---|---|
| 2 then 10 | Moon | 3 |
| 3 then 5 | Drop | 4 |
| 4 then 11 | Bloom | 5 |
| 6 then 12 | Bolt | 6 |
| 7 then 9 | Peak | 7 |

![Six pairs in seven turns. Every card is visible. Practice leaves the shuffled record blank.](images/win.png)

If you have eight turns, you probably squeezed in another guess **after** a miss closed. Practice restarts the sequence. Use the numbers on the board to narrate the replay.

### 04.4 / Interrupt a miss

Press **Practice**. Flip **1**, then **2**. Before those two disappear, hit **Practice** again and turn over **4**. Wait two seconds. The new Bloom should still be up with zero turns. If you missed the timing, change `pause 1200` to `pause 5000`, rebuild, restart and refresh. Repeat the sequence and wait six seconds.

![A new Bloom remains visible when the first round’s timer finishes.](images/reset.png)

For a slow-motion demonstration, try replacing `if @state.round is next` with `if yes` during the five-second take. Why did the Bloom vanish and the first round’s turn come back? Restore the identity check **and** `pause 1200`. Save, stop the server and run `npm test && npm run build && npm start`. Refresh before continuing.

### 04.5 / Earn a record

Press **Shuffle**. Use positions to remember what you saw. Play until you find all six pairs. Your first score appears under **Shuffle best**. Shuffle again. The board clears, but the record stays. Can you finish in fewer turns? Practice as often as you like. Only shuffled wins can improve that number. Reload to erase it.

## 05 / Take it to another screen

### 05.1 / Rehearse with only the files you’ll ship

Stop the server with **Ctrl+C**. Run this inside `double-take`.

~~~bash
npm test && npm run build &&
preview=$(mktemp -d) &&
cp public/index.html public/style.css public/app.js "$preview/" &&
ls -1 "$preview" &&
python3 -m http.server 4446 --bind 127.0.0.1 --directory "$preview"
~~~

Open [127.0.0.1:4446](http://127.0.0.1:4446/) in responsive mode at 390 × 844. Tap **1, 1, 8**, then follow the table in 04.3, skipping the deliberate miss. Look for six turns and six pairs. Scroll if the controls fall below the fold.

![The practice board at phone width after a perfect six-turn round.](images/phone.png)

The preview folder should contain exactly three files. No server-side game code is needed. Stop with **Ctrl+C**. If you’re recording a local rehearsal, skip to section 06.

### 05.2 / Put it on a server

For a public URL, use a **new hostname** you control, pointed at a Linux VM with SSH access, sudo, Nginx, Certbot and its Nginx plugin already set up. Allow HTTP and HTTPS to reach that VM. If you already have a static host, upload the same three files together to its document root and skip to the next check.

On your **computer**, replace the two example values below. Use a host without an existing double-take directory or site configuration. Keep credentials private.

~~~bash
remote='your-user@your-server'
site='double-take.example.com'
ssh "$remote" "mkdir double-take-upload" &&
scp public/index.html public/style.css public/app.js "$remote:double-take-upload/" &&
ssh -t "$remote" "sudo mkdir /var/www/$site && sudo install -m 644 double-take-upload/* /var/www/$site/"
~~~

If either directory exists, stop and inspect it. The commands assume a fresh destination. Now connect to the VM.

~~~bash
ssh "$remote"
~~~

On the **VM**, enter the same real hostname again. These commands assume the Debian or Ubuntu Nginx layout with `sites-enabled` included. This block listens for IPv4 traffic. If your hostname also has an AAAA record pointing here, add `listen [::]:80;` directly below `listen 80;` on an IPv6-enabled host. The backslashes preserve the Nginx variables when Bash writes the file.

~~~bash
site='double-take.example.com'
if sudo test ! -e "/etc/nginx/sites-available/$site" &&
sudo test ! -e "/etc/nginx/sites-enabled/$site" &&
sudo tee "/etc/nginx/sites-available/$site" >/dev/null <<NGINX
server {
    listen 80;
    server_name $site;
    root /var/www/$site;
    index index.html;
    location / {
        try_files \$uri \$uri/ =404;
    }
}
NGINX
then
  echo "Created the configuration for $site."
else
  echo "STOP. Check the hostname, existing configuration and permissions."
fi
~~~

Continue only if you see “Created the configuration” for your hostname. If either file already exists, stop and use another hostname. Read the file you just created and look for your hostname and the literal `$uri`.

~~~bash
sudo cat "/etc/nginx/sites-available/$site"
~~~

Check the output before proceeding. Then run this separate block.

~~~bash
sudo ln -s "/etc/nginx/sites-available/$site" "/etc/nginx/sites-enabled/$site" &&
sudo nginx -t && sudo systemctl reload nginx
~~~

Wait for a successful configuration test and reload. Verify that the HTTP page shows **Double Take** before requesting HTTPS. Complete the Certbot prompts privately.

~~~bash
page=$(curl -fsS "http://$site/") &&
grep -F '<title>Double Take · Code Come Up</title>' <<<"$page" &&
sudo certbot --nginx -d "$site"
~~~

### 05.3 / Check the URL a viewer will use

From any Bash terminal with curl, set `site` to the actual hostname serving your files. This works for the VM and for a static host serving from the site root. If you used a subfolder, include it after the hostname. Leave off the trailing slash.

~~~bash
site='double-take.example.com'
curl -fsSI "https://$site/"
curl -fsSI "https://$site/style.css"
curl -fsSI "https://$site/app.js"
~~~

Look for successful responses and HTML, CSS and JavaScript content types respectively. Some hosts return HTML for a missing script. Check the content type even if the status is 200. Open the HTTPS page on a phone, tap **1, 1, 8** and verify one pair in one turn. Try **2, 3**. Wait for the Moon and Drop to disappear.

## 06 / A perfect game

### 06.1 / Find the false celebration

A viewer wants a special message for a flawless game. Someone suggests checking whether the counter says six. Think back to the board with one miss and five pairs. How many turns had you taken?

In **src/game.mamba**, insert this at the left margin above `share`.

~~~mamba
perfect = (round) -> round.turns is 6
~~~

Add `, perfect` after `won` inside the braces on both the `share` line and the corresponding `grab` line in **test.mamba**. Append this test to **test.mamba**.

~~~mamba
six = [1,8,2,10,3,5,4,11,6,12]
almost = six.reduce flip, again
clean = six.concat([7,9]).reduce flip, start
assert.equal perfect(almost), no
assert.equal perfect(clean), yes
assert.equal perfect(result), no
present 'Six turns and all twelve cards.'
~~~

Run `npm test`. Look for **true !== false**. The first assertion caught the premature celebration. `reduce` walks the IDs one at a time, feeding each returned round to the next flip. The difference between `again` and `start` is one missed turn.

### 06.2 / Ask two questions

Replace the `perfect` line in **src/game.mamba**.

~~~mamba
perfect = (round) -> won(round) and round.turns is 6
~~~

Add `, perfect` after `won` in the game import in **src/app.mamba**. Directly below the line that sets the “All six pairs” message, add this with six leading spaces.

~~~mamba
      note = 'Perfect game!' if perfect next
~~~

~~~bash
npm test && npm run build && npm start
~~~

Expect five passing messages. Refresh [the game](http://127.0.0.1:4445/) and repeat 05.1. Expect **Perfect game!** Press Practice and repeat 04.1 through 04.3. Before the last pair you should see **A pair! Keep going.** At the end you should see **All six pairs in 7 turns!**

**Restore the original version.** Stop the server. Remove the new function, the extra line in `tap`, the appended test and all three `, perfect` additions. Save. Run `npm test && npm run build && npm start` and check for the original four messages. Refresh and repeat the six-turn win. The ordinary win message is back. Stop with **Ctrl+C**.

Read [Structs and Types](https://codecomeup.com/learn/3-11-structs-and-types/) and sketch a type for a card. Walk through [waitForIt](https://codecomeup.com/learn/3-12-waitforit/) with the interrupted miss in mind. For a second pass, trace a tap through [Kofu events](https://kofu.codecomeup.com/docs/events/) and [components](https://kofu.codecomeup.com/docs/components/). What would you gain by keeping an ID lookup table beside the deck? What would it cost on a board with just twelve cards?
