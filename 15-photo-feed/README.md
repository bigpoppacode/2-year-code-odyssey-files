# 15 · Build an Instagram-Style Photo App in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**What happens if I tap the heart twice?**

Imagine a heart button sending the same request twice on a train. Do we want two fans or just one very enthusiastic Kai?

In **Color Roll** we’ll work on **uploads and reactions**. Upload a photo, caption it and see it in your profile grid. Open a friend’s photo and leave a like or a comment.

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

Visit [the local app](http://127.0.0.1:4615/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Give a photo one owner

Use one list of names per photo. Remove the caller’s name before adding it for a like. Repeating a like now leaves exactly one name. Removing the like leaves a separate conversation untouched.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
seed = -> {photos: []}

view = (db, me, route) ->
  owner = if route in ['Ren','Kai','Sol'] then route otherwise me
  photos = db.photos.filter (photo) -> photo.owner is owner
  {owner, photos}

edit = (db, me, action, take) ->
  if action is 'publish'
    image = take 'image', 80000
    unless /^data:image\/png;base64,iVBORw0KGgo[A-Za-z0-9+/]+=*$/.test image
      panic problem 400, 'Use a PNG thumbnail.'
    id = String(db.photos.length + 1)
    db.photos.unshift {id, owner:me, image, caption:take('caption'), hearts:[], comments:[]}
    return 'On your roll.'
  if action in ['like','unlike','comment']
    id = take 'id'
    photo = db.photos.find (item) -> item.id is id
    panic problem 404, 'Photo missing.' unless photo
    if action is 'comment'
      photo.comments.push {by:me, text:take('text')}
      return 'Comment posted.'
    photo.hearts = photo.hearts.filter (name) -> name isnt me
    photo.hearts.push me if action is 'like'
    return 'Reaction saved.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Turn a file into a thumbnail

A profile is one owner’s slice of the photo array. The caption doubles as alternative text. The supplied thumbnail helper redraws a small image onto canvas and turns it into PNG before upload. See if you can spot where the selected account changes the label on the button.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab thumbnail from './support.js'
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  upload: (event) =>
    event.preventDefault()
    field = event.target
    fields = make FormData(field)
    attempt
      image = waitForIt thumbnail fields.get('photo')
      @send 'publish', {image, caption:fields.get('caption')}, field
    onFail issue
      @setState {note:'Choose a small JPEG or PNG.'}

  tile: (photo) ->
    id = photo.id
    selected = photo.hearts.includes @state.desk.me
    div '.card', {key:id}, =>
      img {src:photo.image, alt:photo.caption}
      strong photo.caption
      div '.row', =>
        span if photo.hearts.length is 1 then '1 like' otherwise "#{photo.hearts.length} likes"
        if selected then @act 'Unlike', 'unlike', {id} otherwise @act 'Like', 'like', {id}
      forEvery item in photo.comments
        p "#{item.by} · #{item.text}"
      @compose 'Comment', 'comment', (=> @field 'Write a comment', 'text'), {id}

  screen: (data, me, route) ->
    div '.row', =>
      forEvery owner in ['Ren','Kai','Sol']
        @link owner + '’s grid', owner
    h2 "#{data.owner} / profile"
    div '.tiles', =>
      if me is data.owner
        form '.card', {onsubmit:@upload}, =>
          @field 'Photo · PNG or JPEG', 'photo', {type:'file', accept:'image/png,image/jpeg'}
          @field 'Caption', 'caption'
          button {disabled:@state.busy}, 'Publish'
      p 'Empty roll.' unless data.photos.length
      forEvery photo in data.photos
        @tile photo

mount Lesson, document.querySelector('#app')
```

Use an invented scene under 4 MB. The browser keeps a small thumbnail only. The server checks a PNG prefix and length, which is insufficient for accepting untrusted public uploads.

## 4 · Trade a heart and a comment

Run `npm start` and reopen [the app](http://127.0.0.1:4615/). Click Refresh in another tab to fetch a change.

**On-screen proof** — Post a picture in one account and like it in another. Refresh the profile.

As Ren, upload a small fictional landscape with the caption “Last light”. Click Publish. As Kai open Ren’s grid, click Like and comment “Keep that color”. Refresh Ren’s tab and reload. The grid shows the caption, one like and Kai’s comment.

**Try this next** — Show one account liking and unliking a photo from two different views.

![Color Roll · proof](images/proof.png)

![Color Roll · removed](images/removed.png)

## 5 · Take back a like

**Remove the like and verify the count.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

Open Ren’s grid as Kai again. A second intentional tap sends unlike. Reload Ren and count zero likes while the comment remains. The API test also sends like twice without an intervening unlike. That models a network retry and keeps the count at one.

</details>

## 6 · Count the same fan once

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  image = 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+jRZkAAAAASUVORK5CYII='
  waitForIt send ren, 'publish', {image:'bad',caption:'Sky'}, 400
  waitForIt send ren, 'publish', {image,caption:'Sky'}
  waitForIt send kai, 'like', {id:'1'}
  waitForIt send kai, 'like', {id:'1'}
  waitForIt send kai, 'comment', {id:'1',text:'Blue!'}
  first = waitForIt read kai, 'Ren'
  assert.deepEqual first.photos[0].hearts, ['Kai']
  waitForIt send kai, 'unlike', {id:'1'}
  last = waitForIt read ren
  assert.equal last.photos[0].hearts.length, 0
  assert.equal last.photos[0].comments[0].by, 'Kai'
  present 'Two likes from one account make one heart. Comments survive removal.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4715 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4715/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
