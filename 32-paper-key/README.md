# Paper Key

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 32 · Build a Password Generator in MambaScript**

**Does a password generator need the internet?**

Load the workshop and take the browser offline. The Generate button still works. That’s the bet. Let the audience watch your Network panel and decide whether the page keeps its promise. Use throwaway examples only and keep personal credentials out of this exercise.

![Paper Key in the browser](images/open.png)

## 01 / Set up the workshop

Choose a length and character sets, generate a random password locally and copy it without sending it to a server.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4632/](http://127.0.0.1:4632/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Decide who can enter the draw

The switches form an allowed alphabet. A short sample may skip an enabled category. We make no promise that every group will appear. A disabled group must never appear.

Create **src/rules.mamba**.

~~~mamba
groups =
  Lowercase: 'abcdefghijklmnopqrstuvwxyz'
  Uppercase: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
  Digits: '0123456789'
  Symbols: '!$%&*+-=?@'

alphabet = (names, omit) ->
  pool = names.map((name) -> groups[name]).join ''
  return pool unless omit
  confusing = '0O1Il'
  Array.from(pool).filter((letter) -> not confusing.includes(letter)).join ''
~~~

## 03 / Give every character the same number of tickets

A byte offers 256 values. For ten digits, 250 values split evenly into groups of ten. Mapping all 256 directly by remainder gives six digits an extra chance. Reject 250 through 255 and draw again. The browser supplies the bytes. The optional draw parameter gives tests control over this otherwise unpredictable line.

Append to **src/rules.mamba**.

~~~mamba
drawByte = ->
  bytes = make Uint8Array 1
  crypto.getRandomValues bytes
  bytes[0]

generate = (size, pool, draw = drawByte) ->
  unless Number.isInteger(size) and 8 <= size <= 64
    panic make Error 'Pick a whole length from 8 to 64.'
  unless 1 <= pool.length <= 256
    panic make Error 'Choose at least one group.'
  cutoff = 256 - (256 % pool.length)
  result = ''
  while result.length < size
    byte = draw()
    if byte < cutoff
      result += pool[byte % pool.length]
  result

share {groups, alphabet, generate}
~~~

## 04 / Make the bad draw happen first

If 255 accidentally becomes a digit, our first character will be 5. A correct loop discards it and begins with zero. The final check uses actual random bytes but only tests membership and length.

Replace the contents of **test.mamba**.

~~~mamba
grab assert from 'node:assert/strict'
grab {alphabet, generate} from './src/rules.mamba'

digits = alphabet ['Digits'], no
source = [255,250,0,1,2,3,4,5,6,249]
assert.equal generate(8, digits, (-> source.shift())), '01234569'
assert.equal alphabet(['Digits'], yes), '23456789'
assert.throws (-> generate 7, digits)
assert.throws (-> generate 16, '')
assert.throws (-> generate 10.5, digits)
example = generate 64, digits
assert.match example, /^[0-9]{64}$/
present 'Only digits, even after a rejected draw.'
~~~

Run `npm test`. Expect **Only digits, even after a rejected draw.** Trace the values fed to the test. The rejected byte costs one draw and contributes zero characters. If the length changes, check when you advance the loop.

## 05 / Clear stale examples

A previous draw is a bad witness after a switch changes. Clear it on every edit. Reading FormData at click time also respects the browser’s actual checkbox state.

Replace the contents of **src/app.mamba**.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {section, div, h2, form, input, label, button, p, span} from '@codecomeup/kofu/view'
grab {groups, alphabet, generate} from './rules.js'

blueprint Keys inheritsFrom Komponent
  state: -> {value:'', note:'Choose your alphabet.', pool:''}

  roll: (event) =>
    event.preventDefault()
    fields = make FormData event.target
    pool = alphabet fields.getAll('group'), fields.has('omit')
    attempt
      value = generate Number(fields.get('size')), pool
      @setState {value, pool, note:"#{value.length} characters · Allowed below"}
    onFail issue
      @setState {value:'', pool:'', note:issue.message}

  copy: =>
    attempt
      waitForIt navigator.clipboard.writeText @state.value
      @setState {note:'Copied. Replace the clipboard after practice.'}
    onFail
      @setState {note:'Clipboard blocked. Select the example and copy manually.'}
~~~

## 06 / Show the result and its evidence

Let visitors check the string themselves. Clipboard access can be refused, so the result also supports ordinary text selection. Look closely at the event attached to the form. Generate submits the form while Copy sits outside it.

Append to **src/app.mamba**.

~~~mamba
  present: ->
    section =>
      form {onsubmit:@roll, oninput: => @setState {value:'', pool:'', note:'Generate a new example.'}}, =>
        label =>
          span 'Length · 8 to 64'
          input {name:'size', type:'number', min:8, max:64, required:yes, value:16}
        div '.buttons', =>
          forEvery name in Object.keys groups
            label '.card', =>
              input {type:'checkbox', name:'group', value:name}
              span name
        label =>
          input {type:'checkbox', name:'omit'}
          span 'Skip lookalikes · 0 O 1 I l'
        button 'Generate'
      div '.highlight.stack', =>
        h2 @state.value or 'Throwaway example'
        p {role:'status'}, @state.note
        p '.pool', @state.pool
        button {onclick:@copy, disabled:not @state.value}, 'Copy'

mount Keys, document.querySelector('#app')
~~~

## 07 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4632/](http://127.0.0.1:4632/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Generate a disposable example offline and check its length and allowed characters.

1. In Chromium DevTools, choose Network and set throttling to **Offline** after loading the page. Clear the request list and leave the page open.
2. Select **Digits** alone, set length to **16** and generate. Count the digits, then compare them with the allowed row. Try again. The request list should stay empty.
3. Enable **Skip lookalikes**, generate again and check that 0 and 1 are absent. Press **Copy** from the focused page. Paste into a blank local scratchpad, check the two strings and overwrite your clipboard with ordinary text.

![Paper Key after the demonstration](images/proof.png)

## 08 / Take another pass

**Offer a switch to omit ambiguous characters.**

Compare the pool before and after every toggle. The filter in `alphabet` removes each member of `confusing` before the random draw. With digits alone, the only candidates left should be 23456789. Add the lowercase letter o to `confusing`, select Lowercase and use the allowed row to check your edit. Restore the original string afterwards.

## 09 / Reset and rehearse the release

Return throttling to Online. Reload to discard the on-screen example. Reloading has no control over a copy you put on your clipboard.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4632/](http://127.0.0.1:4632/) in a fresh browser context and repeat the proof. The deployable files are public/index.html, public/style.css and public/app.js. The local server serves exactly that directory. Keep the relative paths intact. Finish with **Ctrl+C**. Nothing needs to leave loopback.
