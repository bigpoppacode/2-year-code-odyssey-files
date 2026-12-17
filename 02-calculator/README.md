# Calculator

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

> **Two ways in.** For the full exercise, follow section 00 from an empty directory. To use the prepared workspace, read 00.1, then run the commands below from this guide’s folder. Use a fresh destination. This replaces the setup in 00.2 and 00.3.
>
> ~~~bash
> cp -R starter calculator
> cd calculator
> npm ci
> npm test && npm run build && npm start
> ~~~
>
> Visit http://127.0.0.1:4363/ and press **Make a prediction**. Stop with Ctrl+C. Start section 01 from inside `calculator`. When a step says to create a file that already exists, replace the starter contents completely. Keep any code the guide tells you to append. The starter test only checks the installation.

**Code Come Up · Build 02 · A keyboard and touch calculator in MambaScript and Kofu**

I meant to type **12**. My finger hit the 3 on the way out.

![The calculator shows an accidental 123.](images/typo.png)

I’ve got five shirts at $12 apiece. Can I fix that one digit, tap the multiplication button, type 5 and hit Enter? I want the keyboard and the buttons to feel like the same calculator.

That little mistake will drive the whole build. You’ll write a function that handles one key at a time, test it without a browser, draw a keypad, and put the finished calculator on the web. You’ll also give a useful answer when somebody inevitably divides by zero.

## 00 / Get ready to build

### 00.1 / Decide what the keys mean

Look at the screenshot above. Which key would you reach for, AC or ⌫? Write down what should be left on screen after that press.

This is a pocket calculator. It finishes one operation at a time. Enter `2 + 3 × 4 =` and it adds 2 and 3 first, then multiplies 5 by 4. A calculator that follows algebraic precedence would give 14. Ours will give 20. That choice belongs in a test.

You’ll need a Linux terminal with Bash, Node.js 24, npm 11, a code editor and a browser. We’ll use Python 3 for a local check of the files you could upload. The MambaScript and Kofu extensions in VS Code are optional. This build stands on its own.

~~~bash
node --version
npm --version
python3 --version
~~~

I used Node 24.13.0 and npm 11.6.2. Install any missing tools before you start. Keep server credentials private and close unrelated browser tabs before sharing your screen.

### 00.2 / Make a working folder

Start in the directory where you keep your projects. If you already have a folder named `calculator`, pick a fresh parent directory. Run this block once.

~~~bash
mkdir calculator &&
cd calculator &&
npm init -y &&
npm install --save-exact mambascript@2.0.4 @codecomeup/kofu@2.0.4 esbuild@0.25.12 &&
mkdir src public &&
printf 'node_modules/\nbuild/\npublic/calculator.js\n' > .gitignore
~~~

Open **calculator** in your editor. From now on run terminal commands in this folder unless the guide explicitly takes you to a server. If anything fails, stop at that step and read the first error. The `&&` between commands keeps a failed step from starting the next one.

### 00.3 / Tell npm what to run

~~~bash
npm pkg set 'scripts.test=mamba --strict test.mamba' 'scripts.build=mamba --strict -c --esm src/keys.mamba src/calculator.mamba -o build && esbuild build/calculator.js --bundle --minify --outfile=public/calculator.js' 'scripts.start=esbuild --servedir=public --serve=127.0.0.1:4363'
npm pkg get scripts
~~~

Look for three names. `test` plays key sequences through your code. `build` compiles the MambaScript files to JavaScript, then packages the interface, arithmetic and Kofu into one script. `start` serves the public folder on your own computer. We’ll run each command once its files exist.

Keep `package.json` and `package-lock.json`. Here’s where the five files you’ll write fit after a successful build.

~~~text
calculator/
  package.json
  package-lock.json
  .gitignore
  src/
    keys.mamba         ← what each key does
    calculator.mamba   ← what the user sees and presses
  test.mamba           ← key sequences and expected answers
  build/
    keys.js            ← generated
    calculator.js      ← generated
  public/
    index.html         ← page
    style.css          ← layout and colors
    calculator.js      ← generated browser bundle
~~~

## 01 / Fix a typing mistake

### 01.1 / Keep the dot

Say “twelve point” out loud, then stop. You know there’s another digit coming. If the calculator immediately turns `"12."` into a number, the dot disappears. There’s no way to tell whether the next 5 should give you 125 or 12.5.

![The display holds 12, 12. and 12.0 as different text entries. A calculation can read all three as the number 12.](images/entry.svg)

Enter `0 + 12.0 =` to see 12. Entering `12.0 =` alone leaves the text as typed because there’s no operation to perform.

A **string** is text. You can chop a character off the end of a string or add another one. A **number** is something we can multiply. Keep the display as text until you have an operation to perform.

Create **src/keys.mamba**. This is the first of three blocks for the file. Use two spaces for each indentation level. The last expression of a MambaScript function gives the caller its result.

~~~mamba
fresh = ->
  text: '0'
  left: ''
  op: ''
  phase: 'typing'
  line: ''

# Until an operator arrives, "12." and "12" are different entries.
edit = (text, key) ->
  if key is 'Backspace'
    shorter = text.slice 0, -1
    return '0' if shorter in ['', '-']
    return shorter
  if key is '.'
    return text if text.includes '.'
    return text + '.'
  return text if text.replace('-', '').replace('.', '').length >= 10
  return key if text is '0'
  return '-' + key if text is '-0'
  text + key
~~~

`fresh()` gives you the five fields the calculator remembers. `text` is the big display. `left` and `op` hold the first number and the operation. `phase` tells the next key how to behave. `line` is the small line of working above the display.

`slice 0, -1` keeps everything except the last character. A single digit would leave an empty display, so we put back a zero. The same guard catches a minus sign left on its own. We limit typed entries to ten digits, counting neither the sign nor the decimal point.

### 01.2 / Watch Backspace work

Temporarily add these lines to the **bottom of src/keys.mamba**, flush left.

~~~mamba
present edit('123', 'Backspace')
present edit('0', 'Backspace')
present edit('12', '.')
present edit('12.', '5')
~~~

Save, then run this in the terminal.

~~~bash
npx --no-install mamba --strict src/keys.mamba
~~~

Expect four separate lines.

~~~text
12
0
12.
12.5
~~~

**Your turn.** Change the last key from `'5'` to `'.'`. Predict the fourth line, then run the same command. It should still be `12.`. Locate the guard that prevents the extra dot. Remove the four temporary `present` lines and save before continuing.

## 02 / Work one key at a time

### 02.1 / Do the arithmetic

Append this second block to **src/keys.mamba**. Start at the left margin with a blank line above it.

~~~mamba
# Each calculation has exactly two inputs and one operation.
solve = (left, op, right) ->
  a = Number left
  b = Number right
  return 'Divide by zero' if op is '/' and b is 0
  value = a + b
  value = a - b if op is '-'
  value = a * b if op is '*'
  value = a / b if op is '/'
  return 'Out of range' unless Number.isFinite value
  String Number(value.toPrecision(10))

symbol = (key) ->
  return '×' if key is '*'
  return '÷' if key is '/'
  return '−' if key is '-'
  key
~~~

The `+` sign can join strings. If you add the text `"12"` to the text `"5"` you get `"125"`. Here we call `Number` on each input so `+` adds them to make 17. The caller supplies one of four operators. The display can show × while the code uses the same `*` you can type on a keyboard.

For everyday calculations we round each result to ten significant digits. `toPrecision(10)` gives us text, `Number` drops unnecessary trailing zeros and `String` gives the display its text again. Try 1 divided by 3. That last digit has to stop somewhere. This calculator uses ordinary JavaScript numbers, so rounding can accumulate over several operations. Use this as a teaching tool for everyday arithmetic.

### 02.2 / Give the next key some context

![Pressing 5 appends to 12 while typing, begins the second number after multiply, or starts over after an answer.](images/states.svg)

Cover the right column. Why does 5 sometimes extend a number and sometimes replace it? The **phase** records where you are in the calculation.

| Phase | What the calculator remembers | What a digit does |
| --- | --- | --- |
| typing | You’re editing a number. | Extend the entry, replacing a leading zero. |
| waiting | You picked an operation. | Start the second number. |
| answer | You finished a calculation. | Start fresh. An operator can reuse the answer. |
| error | Something stopped the calculation. | Clear the error and start fresh. |

Append the third and final block to **src/keys.mamba**. The file ends with `share` so our tests and the interface can both use it.

~~~mamba
# One key goes in. A complete description of the display comes out.
press = (state, key) ->
  return fresh() if key is 'Escape'
  {text, left, op, phase, line} = state
  if /^[0-9.]$/.test key
    return press(fresh(), key) if phase in ['answer', 'error']
    text = '0' if phase is 'waiting'
    return {text: edit(text, key), left, op, phase: 'typing', line}
  if key is 'Backspace'
    return state if phase is 'waiting'
    return fresh() unless phase is 'typing'
    return {text: edit(text, key), left, op, phase, line}
  return state if phase is 'error'
  if key is '±'
    return state if phase is 'waiting' or Number(text) is 0
    text = if text.startsWith('-') then text.slice(1) otherwise '-' + text
    line = '' if phase is 'answer'
    return {text, left, op, phase, line}

  return state unless key in ['+', '-', '*', '/', '=']
  ready = op isnt '' and phase is 'typing'
  return state if key is '=' and not ready
  if ready
    line = "#{left} #{symbol(op)} #{text} ="
    text = solve left, op, text
    if text in ['Divide by zero', 'Out of range']
      return {text, left: '', op: '', phase: 'error', line}
    if key is '='
      return {text, left: '', op: '', phase: 'answer', line}
  {text, left: text, op: key, phase: 'waiting', line: "#{text} #{symbol(key)}"}

share {fresh, edit, solve, symbol, press}
~~~

Try reading the last few lines with two examples. In `8 + ÷`, no second number has arrived. All we do is replace the pending plus with division. In `8 + 2 ÷` we already have both numbers, so we finish the addition first and hold 10 for the division.

`press` gives back a complete new state for a change. An ignored key can return the same state. That makes the next test almost as simple as reading a tape of keystrokes. See [conditions](https://mambascript.org/docs/basics/if-unless-otherwise/) and [loops](https://mambascript.org/docs/basics/forevery/) if the syntax is new to you.

### 02.3 / Test the exact moment you’ll record

Create **test.mamba** next to `package.json`. A quoted key like `'Backspace'` is a single item in the list. Each call to `press` receives the result of the previous call.

~~~mamba
grab assert from 'node:assert/strict'
grab {fresh, press} from './src/keys.mamba'

run = (keys) ->
  state = fresh()
  forEvery key in keys
    state = press state, key
  state

# Spell out named keys. A single character is already one key.
check = (keys, expected) ->
  actual = run keys
  assert.equal actual.text, expected, "After #{keys.join(' ')} I saw #{actual.text}"

check ['1','2','3','Backspace','*','5','='], '60'
check ['9','Backspace','Backspace'], '0'
check ['0','0','2','.','0'], '2.0'
check ['.','5','+','.','2','='], '0.7'
check ['1','2','+','3','4','Backspace','='], '15'
present 'Editing passed'

check ['8','-','3','='], '5'
check ['8','+','/','2','='], '4'
check ['2','+','3','*','4','='], '20'
check ['6','±','*','2','='], '-12'
check ['0','.','1','+','0','.','2','='], '0.3'
check ['1','/','3','='], '0.3333333333'
present 'Arithmetic passed'

check ['9','/','0','='], 'Divide by zero'
check ['9','/','0','=','7'], '7'
check ['2','+','3','=','*','4','='], '20'
check ['2','+','3','=','4'], '4'
assert.deepEqual run(['5','+','Escape']), fresh()
assert.equal run(['5','+','=']).phase, 'waiting'
assert.equal run(['1','2','*','5','=']).line, '12 × 5 ='
present 'Recovery and display passed'
~~~

~~~bash
npm test
~~~

You should see these three lines below the npm heading.

~~~text
Editing passed
Arithmetic passed
Recovery and display passed
~~~

**Check that the test really catches your mistake.** In the first `check` line, remove `'Backspace',` but keep the expected `'60'`. Save and rerun `npm test`. The result should be **615** because the input is now 123 × 5. Restore the missing key, save and get all three groups passing again.

Add this permanent test at the bottom of **test.mamba** for the second dot you tried earlier. Save and run `npm test` again. The new check passes silently.

~~~mamba
check ['3','.','.','4','0'], '3.40'
~~~

## 03 / Make a keypad you can click

### 03.1 / Load the page

Create **public/index.html**.

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Calculator · Code Come Up</title>
  <link rel="stylesheet" href="./style.css">
  <script src="./calculator.js" defer></script>
</head>
<body>
  <div id="app"></div>
</body>
</html>
~~~

The browser will put the page together before it runs the deferred script. That gives Kofu a real element named `app` to work with. The two relative paths will work on your computer and on a static host.

### 03.2 / Send buttons and keys through the same function

Create **src/calculator.mamba**. Notice `./keys.js` in the third line. The compiler puts both JavaScript modules in `build`. The bundler resolves that path there. The test imports `./src/keys.mamba` directly because MambaScript is running the test.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, h1, div, p, button} from '@codecomeup/kofu/view'
grab {fresh, press, symbol} from './keys.js'

keys = [
  'Escape', '±', 'Backspace', '/'
  '7', '8', '9', '*'
  '4', '5', '6', '-'
  '1', '2', '3', '+'
  '0', '.', '='
]

blueprint Calculator inheritsFrom Komponent
  state: -> fresh()

  send: (key) -> @setState press(@state, key)

  komponentDidMount: ->
    @handle = (event) =>
      return if event.ctrlKey or event.metaKey or event.altKey
      return if event.key is 'Enter' and event.target.tagName is 'BUTTON'
      key = if event.key is 'Enter' then '=' otherwise event.key
      return unless key in keys
      event.preventDefault()
      event.target.blur() if event.target.tagName is 'BUTTON'
      @send key
    window.addEventListener 'keydown', @handle

  komponentWillUnmount: ->
    window.removeEventListener 'keydown', @handle

  keycap: (key) ->
    label = symbol key
    label = 'AC' if key is 'Escape'
    label = '⌫' if key is 'Backspace'
    style = 'digit'
    style = 'action' if key in ['Escape', 'Backspace', '±']
    style = 'operator' if key in ['+', '-', '*', '/']
    style = 'equals' if key is '='
    click = (event) =>
      event.target.blur() if event.detail > 0
      @send key
    attrs = {className: style, onclick: click}
    attrs['aria-label'] = 'Delete last digit' if key is 'Backspace'
    attrs['aria-label'] = 'Change sign' if key is '±'
    attrs['aria-label'] = 'All clear' if key is 'Escape'
    button attrs, label

  present: ->
    main =>
      p '.brand', 'CODE COME UP   /   02'
      h1 'Calculator'
      div '.case', =>
        div '.screen', =>
          p '.line', @state.line or 'Ready'
          size = if @state.text.length > 10 then 'small' otherwise 'large'
          p {role: 'status', className: size}, @state.text
        div '.pad', =>
          forEvery key in keys
            @keycap key
      p '.hint', 'Backspace deletes a digit. Esc clears all.'

mount Calculator, document.querySelector('#app')
~~~

Follow the multiplication button. `keycap` draws a × and remembers `*`. A click passes `*` to `send`. Pressing the physical `*` key takes a different path into the same function. Both paths call `press` once. Kofu’s `setState` supplies the new display values to `present`.

~~~text
Click × ───────┐
               ├── send("*") → press(state, "*") → setState → present
Type * ────────┘
~~~

**Why the focus code matters.** Click 5, then press Enter. If the button still has focus, the browser can activate 5 again. Our pointer click releases focus from the actual button using `event.target`. When you use Tab to focus a button, Enter and Space still activate it. The handler leaves those keyboard interactions to the browser. Use `=` to evaluate from any button.

`komponentDidMount` registers the keyboard listener once. `komponentWillUnmount` removes that same listener if the calculator leaves the page. Registering it inside `present` could add a new listener on every redraw.

Read more about [blueprints](https://mambascript.org/docs/basics/blueprints/), [components](https://kofu.codecomeup.com/docs/components/) and [events](https://kofu.codecomeup.com/docs/events/).

### 03.3 / Style the display and buttons

Create **public/style.css**. Four equal columns keep the numbers lined up. The final row has just three keys, so the equals button takes the last two spaces. The display uses a smaller size for long answers and errors.

~~~css
* { box-sizing: border-box }
body {
  margin: 0; min-height: 100vh; display: grid; place-items: center;
  background: radial-gradient(ellipse at top, #242333, #0b0b10 78%);
  color: #fff6e3; font: 17px/1.4 system-ui;
}
main { width: min(92vw, 420px); padding: 24px 0 }
p, h1 { margin: 0 }
.brand { color: #ffda76; font: bold 12px monospace; letter-spacing: .22em }
h1 { font-size: 40px; margin: 4px 0 18px; letter-spacing: -.04em }
.case {
  border: 1px solid #42414e; border-radius: 28px;
  padding: 16px; background: #1c1c26; box-shadow: 0 20px 60px #0005;
}
.screen {
  text-align: right; padding: 18px 12px; background: #101016;
  border-radius: 16px; font-family: monospace; overflow-wrap: anywhere;
}
.line { color: #ffda76; font-size: 17px; min-height: 24px }
[role=status] {
  display: grid; align-items: center; min-height: 66px;
  line-height: 1.12; letter-spacing: -.04em;
}
.large { font-size: clamp(30px, 9vw, 54px) }
.small { font-size: clamp(19px, 5.5vw, 31px) }
.pad {
  display: grid; grid-template-columns: repeat(4, 1fr);
  gap: 9px; margin-top: 16px;
}
button {
  background: #30303e; color: inherit; font: 600 24px system-ui;
  border: none; border-radius: 15px; min-height: clamp(48px, 8vh, 68px);
  cursor: pointer; touch-action: manipulation;
}
.action { color: #90e6d6; font-size: 21px }
.operator { color: #ffda76; background: #443929 }
.equals { grid-column: span 2; background: #ffda76; color: #19130b }
button:hover { filter: brightness(1.18) }
button:active { transform: translateY(2px) }
button:focus-visible { outline: 2px solid white; outline-offset: 2px }
.hint { margin-top: 20px; font-size: 14px; text-align: center; color: #c5c4ce }
~~~

### 03.4 / Start the calculator

~~~bash
npm test && npm run build && npm start
~~~

Leave that terminal running. Visit [127.0.0.1:4363](http://127.0.0.1:4363/). Look for **Ready**, a zero and nineteen buttons. If you edit MambaScript, run `npm run build` from a second terminal in the project folder, then refresh the browser.

![The calculator at startup with a zero, an empty calculation and the gold equals button.](images/start.png)

## 04 / Try the demo

### 04.1 / Fix one digit

Start with **AC**. Type `123`, then press **Backspace** once. You should still have 12. Click **×**, then click **5**. Stop before you hit Enter.

![The small line shows 12 times, and the big display shows 5.](images/pending.png)

Point to the two numbers. The first one is safe in `left`. The second one is in `text`. Ask what the calculator will show if you press Enter now.

### 04.2 / Reveal the answer

Press **Enter**. Five shirts at $12 each cost **$60**. Your display should show the whole calculation above the result.

![The working line reads 12 × 5 = and the answer is 60.](images/result.png)

Press **+**, then **4**, then **=**. Look for 64. Now type **7**. The previous answer should disappear. Explain why one key kept the answer and the other started over.

### 04.3 / Try to break it

Press **Escape** or **AC** before each row.

| Keys | What to watch for |
| --- | --- |
| `8 + / 2 =` | The pending operator changes to ÷. The result is 4. |
| `2 + 3 * 4 =` | The first addition finishes when you press `*`. The answer is 20. |
| `3 . . 4 0` | Only one decimal point appears. The trailing zero stays. |
| `6`, click **±**, then `* 2 =` | The answer is −12. |
| `1 2 + 3 4`, Backspace, `=` | The second number becomes 3, so the answer is 15. |
| `9 / 0 =` | The display explains the error. Type 7 to recover. |

![The calculator shows Divide by zero and keeps the attempted calculation above it.](images/error.png)

Try **Tab** from a freshly loaded page until you see the outline around 7. Press **Enter** and **Space**. You should see 77. Both keys activate the focused button. Now click **AC** and type `.5+.2=` at phone width. Check that all four button columns fit.

![At 375 pixels wide the keypad fits the display and shows 0.5 plus 0.2 equals 0.7.](images/phone.png)

### 04.4 / Add a shortcut yourself

People often type the letter `x` for multiplication. Give them that shortcut. Can you do it without touching the arithmetic or adding another button?

Try it first. Look for the line in `src/calculator.mamba` that converts Enter into an equals sign. The next line rejects keys we don’t recognize. Where should your change go?

**Check your work.** Add this one line between those two lines, with the same indentation as the `key = if ...` line.

~~~mamba
      key = '*' if key in ['x', 'X']
~~~

In your second terminal, run `npm test && npm run build`. Reload and try `12x5=`, then `12X5=`. Both should give 60. The tests only exercise `keys.mamba`. A browser check is how you prove the new shortcut works. Remove the extra line and rebuild to return to the downloadable version, or keep your shortcut in your own copy.

## 05 / Ship the calculator

### 05.1 / Rehearse from a clean directory

Stop the local server with **Ctrl+C**. Save all files. From the project root, run this block in Bash. It copies only the three files your browser needs to a new, temporary folder and starts a second server there.

~~~bash
npm test && npm run build &&
preview=$(mktemp -d) &&
cp public/index.html public/style.css public/calculator.js "$preview/" &&
ls -1 "$preview" &&
python3 -m http.server 4364 --bind 127.0.0.1 --directory "$preview"
~~~

Visit [127.0.0.1:4364](http://127.0.0.1:4364/) and use both mouse and keyboard to repeat `123`, Backspace, `*5=`. You should get 60 with only three files in the preview folder. Refresh to confirm that the display returns to zero. Stop the preview with **Ctrl+C**.

### 05.2 / Put it on a server

For a public URL, use a **new hostname** you control, pointed at a Linux VM with SSH access, sudo, Nginx, Certbot and its Nginx plugin already set up. Allow HTTP and HTTPS to reach that VM. If you already have a static host, upload the same three files together to its document root and skip to the next check.

On your **computer**, replace the two example values below. Use a host without an existing calculator directory or site configuration. Keep credentials private.

~~~bash
remote='your-user@your-server'
site='calc.example.com'
ssh "$remote" "mkdir calculator-upload" &&
scp public/index.html public/style.css public/calculator.js "$remote:calculator-upload/" &&
ssh -t "$remote" "sudo mkdir /var/www/$site && sudo install -m 644 calculator-upload/* /var/www/$site/"
~~~

If either directory exists, stop and inspect it. The commands assume a fresh destination. Now connect to the VM.

~~~bash
ssh "$remote"
~~~

On the **VM**, enter the same real hostname again. These commands assume the Debian or Ubuntu Nginx layout with `sites-enabled` included. This block listens for IPv4 traffic. If your hostname also has an AAAA record pointing here, add `listen [::]:80;` directly below `listen 80;` on an IPv6-enabled host. The backslashes preserve the Nginx variables when Bash writes the file.

~~~bash
site='calc.example.com'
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

Wait for a successful configuration test and reload. Verify that the HTTP page shows **Calculator** before requesting HTTPS. Complete the Certbot prompts privately.

~~~bash
page=$(curl -fsS "http://$site/") &&
grep -F '<title>Calculator · Code Come Up</title>' <<<"$page" &&
sudo certbot --nginx -d "$site"
~~~

### 05.3 / Check the URL a viewer will use

From any Bash terminal with curl, set `site` to the actual hostname serving your files. This works for the VM and for a static host serving from the site root. If you used a subfolder, include it after the hostname. Leave off the trailing slash.

~~~bash
site='calc.example.com'
curl -fsSI "https://$site/"
curl -fsSI "https://$site/style.css"
curl -fsSI "https://$site/calculator.js"
~~~

Expect a 200 response for each file. Open your actual HTTPS address on a phone using mobile data. Tap 9, ÷, 0 and =. Once you see the message, tap 7 and make sure you can use the calculator again. Finish with the same five shirts you started with.

## 06 / If you get stuck

| Symptom | First thing to check |
| --- | --- |
| npm can’t find the test | Run `pwd` and `npm pkg get scripts`. Your terminal should be in the folder with `test.mamba` and `package.json`. |
| The test prints 615 | Check whether you restored `'Backspace',` in the very first sequence. |
| 12 + 5 gives 125 | Check that both operands go through `Number` in `solve`. |
| I type a dot and it disappears | Keep `text` as a string while editing. Check the temporary four-line experiment in 01.2. |
| Blank page | Inspect the browser console. Check the spelling of `app`, the `defer` attribute and the generated `public/calculator.js`. |
| I click 5 and Enter gives me 55 | Check that a pointer click releases focus on `event.target`. Save, rebuild and refresh. |
| A single key counts twice | Register one listener when the component mounts. Remove the same function when it unmounts. |
| I see an older version after uploading | Verify the public script URL, then compare the public result with the clean three-file preview. |

**One question to take with you.** A phone number can begin with a zero. A price can end with a zero. If you turn either into a number the instant somebody starts typing, what information could you lose?
