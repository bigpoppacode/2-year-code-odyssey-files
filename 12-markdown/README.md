# Margin Notes

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · Build 12 · Text transformation with MambaScript and Kofu**

## What does a second hash mark change?

A reporter hands you one line of copy and asks for a smaller headline. Put the cursor after the first hash and type another. The headline shrinks. The file grows by one character.

![Type a heading and a list. Save the Markdown and reopen the source.](images/proof.png)

Write on the left, see the formatted page on the right and download the original Markdown file when you’re done.

## 1 / Open the studio

Use Bash, Node 24, npm 11, Python 3 and a browser. Start in this guide’s folder with a fresh name for your working copy. Keep `completed/` handy as an answer key.

```bash
cp -R starter my-markdown
cd my-markdown
npm ci
npm test
npm run build
npm start
```

Open [the studio](http://127.0.0.1:4612/). Look for **Studio ready**. Stop the server with Ctrl+C. Stay in `my-markdown` for all remaining commands.

The starter supplies the page, styles and pinned packages. The test runs MambaScript directly. The build checks both modules in strict mode, compiles them into `build/`, then bundles Kofu and your code into `public/app.js`. Change the source and rebuild to see edits. Leave generated files alone.

## 2 / Trace one example

Try `# Backstage`, then `## Gear`, then two lines that start with `- `. Think of the left pane as the master copy. Each time it changes, read the lines afresh. The two gear lines belong in one list. A blank line closes that list. This small Markdown dialect handles two heading levels, bullet lists and ordinary text. Inline emphasis and links stay literal.

## 3 / Write the rules

Replace **`src/rules.mamba`** with this listing.

Use an array of blocks so adjacent bullets can share a parent. Only trim the prefix you recognized. An empty line goes into the array as a boundary.

```mamba
parse = (source) ->
  blocks = []
  forEvery line in source.split(/\r?\n/)
    last = blocks[blocks.length - 1]
    if line.startsWith '## '
      blocks.push {kind: 'sub', text: line.slice(3)}
    else if line.startsWith '# '
      blocks.push {kind: 'title', text: line.slice(2)}
    else if line.startsWith '- '
      unless last and last.kind is 'list'
        last = {kind: 'list', items: []}
        blocks.push last
      last.items.push line.slice(2)
    else
      blocks.push {kind: 'copy', text: line}
  blocks

share {parse}
```

## 4 / Catch a bug

A classmate stripped the first two characters from every heading. Their second-level headline started with a space. Count the space in each prefix and make the expected text exact. Also test Windows line endings without changing the saved source.

Replace **`test.mamba`** with this listing.

Import the uncompiled source in tests. Check the shape of the blocks as well as the words in them.

```mamba
grab assert from 'node:assert/strict'
grab {parse} from './src/rules.mamba'

page = parse "# Sound\r\n## Gear\n- Mic\n- Cable\n\n- Clip"
assert.deepEqual page[0], {kind: 'title', text: 'Sound'}
assert.deepEqual page[1], {kind: 'sub', text: 'Gear'}
assert.deepEqual page[2].items, ['Mic', 'Cable']
assert.deepEqual page[4].items, ['Clip']
assert.equal parse('<b>Encore</b>')[0].text, '<b>Encore</b>'
assert.equal parse('#tag')[0].kind, 'copy'
present 'Headings, list boundaries and literal text passed.'
```

Run `npm test`. Read the first failed assertion if it stops. The last message means the examples passed. Finish the screen before building again.

## 5 / Wire up the screen

Replace **`src/app.mamba`** with the following blocks in order. Append each block to the same file, keeping the indentation.

Start with the master copy. The download uses the original string. Give the browser time to start reading the temporary URL before releasing it.

```mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, header, div, h1, h2, p, span, ul, li, input, textarea, button, label} from '@codecomeup/kofu/view'
grab {parse} from './rules.js'

blueprint Editor inheritsFrom Komponent
  state: -> {source: "# Night Shift\nA field guide to the show.\n## Gear\n- Mic\n- Cable"}

  save: ->
    file = make Blob [@state.source], {type: 'text/markdown;charset=utf-8'}
    link = document.createElement 'a'
    link.href = URL.createObjectURL file
    link.download = 'notes.md'
    link.click()
    setTimeout (-> URL.revokeObjectURL link.href), 1000
```

The file picker returns a File. Read it as text, then clear the picker so selecting the same file again still triggers a change.

```mamba
  openFile: (event) ->
    picker = event.target
    file = picker.files[0]
    return unless file
    source = waitForIt file.text()
    picker.value = ''
    @setState {source}

  renderBlock: (block) ->
    if block.kind is 'title'
      h1 block.text
    else if block.kind is 'sub'
      h2 block.text
    else if block.kind is 'list'
      ul -> block.items.forEach (item) -> li item
    else
      p block.text
```

Keep the text area controlled by state. The arrow in its input handler retains the component as `@`, letting us update the preview on every edit.

```mamba
  present: ->
    main =>
      header =>
        span 'Code Come Up  /  12'
        span 'Markdown studio'
      div '.row', =>
        h1 'Margin Notes'
        button '.primary', {onclick: => @save()}, 'Save .md'
      div '.panes', =>
        div '.card', =>
          label '.tag', {for: 'source'}, 'Source'
          textarea '#source', {value: @state.source, oninput: (e) => @setState {source: e.target.value}}
        div '.card.paper', =>
          span '.tag', 'Preview'
          parse(@state.source).forEach (block) => @renderBlock block
      div '.row', =>
        label =>
          span 'Open .md  '
          input {type: 'file', accept: '.md,.txt,.markdown', onchange: (e) => @openFile e}
        span '.hint', 'Opening a file replaces this draft.'

mount Editor, document.querySelector('#app')
```

## 6 / Check the result

```bash
npm test && npm run build && npm start
```

Refresh [the app](http://127.0.0.1:4612/). **Type a heading and a list. Save the Markdown and reopen the source.**

1. Select all in Source. Type `# Backstage`, press Enter, type `- Mic`, press Enter and type `- Cable`. Pause on the single list.
2. Add a second hash at the start. Compare the new heading with the opening shot.
3. Click **Save .md**, then choose the downloaded `notes.md` with **Open .md**. Point to the two hashes and both dashes. Open the download in a plain text editor for a second check.

## 7 / Viewer challenge

**Show raw HTML as text in the preview.**

Try a line containing `<b>Encore</b>`. Predict whether the word will appear in bold.

**Solution.** Keep the paragraph branch as `p block.text`. Kofu creates a text node. Sending that string to an HTML parser would change the meaning of the document and could execute untrusted content. Try the same tag after a heading prefix and a dash. All three show the angle brackets.

## 8 / Restore and rehearse deployment

Reload the page to restore the sample. This editor keeps the current draft in memory, so save anything you need first.

Stop npm with Ctrl+C. Run these commands from your working copy. The first three compare your files with the answer key. A clean comparison prints nothing. Review differences before copying any fixes.

```bash
diff -u ../completed/src/rules.mamba src/rules.mamba
diff -u ../completed/test.mamba test.mamba
diff -u ../completed/src/app.mamba src/app.mamba
npm test && npm run build && python3 -m http.server 4712 --bind 127.0.0.1 --directory public
```

Open [the deployment rehearsal](http://127.0.0.1:4712/) and repeat the proof. Check that the Network panel shows `index.html` (or `/`), `style.css` and `app.js` loading successfully. Those three files belong together at the root of a static host. This local run publishes nothing. Stop it with Ctrl+C.
