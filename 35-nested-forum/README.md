# 35 · Build a Reddit-Style Forum in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**How does a reply stay with the right comment when the votes change?**

“West steps” makes sense under “Library”. Move it under “Clock tower” and the whole group might get lost. Let’s make the connection survive a vote.

In **Branch Club** we’ll work on **nested replies**. Create a community, start a discussion and reply to a specific comment. Switch between the newest and most upvoted posts.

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

Visit [the local app](http://127.0.0.1:4635/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Attach a reply to its parent

Every post has a permanent ID. A top-level discussion points to root. A child points to a real post in the same community. New children can only refer to existing parents, which prevents cycles. Cap nesting at five replies so the smallest screens remain useful.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
seed = -> {clubs:[], posts:[]}

view = (db, me, route) ->
  [club, sort] = route.split '/'
  groups = db.clubs
  active = groups.find (group) -> group.id is club
  posts = db.posts.filter (post) -> post.club is club
  posts.sort (a,b) ->
    delta = if sort is 'top' then b.voters.length - a.voters.length otherwise 0
    delta or Number(b.id) - Number(a.id)
  {groups, active, posts, sort}

edit = (db, me, action, take) ->
  if action is 'create'
    name = take 'name', 32
    panic problem 409, 'That club exists.' if db.clubs.some((group) -> group.name is name)
    db.clubs.push {id:String(db.clubs.length + 1), name}
    return 'Open your community below.'
  if action is 'write'
    club = take 'club'
    parent = take 'parent'
    panic problem 404, 'Unknown community.' unless db.clubs.some((group) -> group.id is club)
    depth = 0
    if parent isnt 'root'
      original = db.posts.find (post) -> post.id is parent and post.club is club
      panic problem 404, 'Unknown parent.' unless original
      depth = original.depth + 1
      panic problem 400, 'Start a new thread.' if depth > 5
    id = String(db.posts.length + 1)
    db.posts.push {id, club, parent, depth, by:me, text:take('text',220), voters:[]}
    return 'Posted.'
  if action is 'vote'
    post = db.posts.find (item) -> item.id is take('id')
    panic problem 404, 'Post missing.' unless post
    post.voters.push me unless post.voters.includes me
    return 'Vote saved.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Draw the conversation tree

The sorted array supplies an order. A recursive function rebuilds the family by selecting each parent’s children from that order. With equal scores the newer post wins the tie. Filtering again for each parent is an easy classroom exercise. A large forum could group by parent once.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  fold: (id) ->
    closed = @state.closed or []
    if closed.includes id
      @setState {closed:closed.filter((item) -> item isnt id)}
    otherwise
      @setState {closed:closed.concat(id)}

  thread: (post, posts) ->
    id = post.id
    closed = (@state.closed or []).includes id
    children = posts.filter (item) -> item.parent is id
    div '.branch', {key:id}, =>
      p '.tag', "#{post.by} / post #{id} / parent #{post.parent}"
      strong post.text
      div '.row', =>
        @act "▲ #{post.voters.length}", 'vote', {id}
        if children.length
          button '.soft', {onclick: => @fold id}, if closed then 'Expand' otherwise 'Collapse'
      unless closed
        forEvery child in children
          @thread child, posts
        if post.depth < 5
          @compose "Reply to #{id}", 'write', (=>
            @field "Reply under #{id}", 'text', {maxlength:220}
          ), {club:post.club, parent:id}

  screen: (data, me, route) ->
    div '.card', =>
      @compose 'Create community', 'create', =>
        @field 'Community name', 'name', {maxlength:32}
      div '.row', =>
        forEvery group in data.groups
          @link group.name, group.id + '/new'
    if data.active
      club = data.active.id
      div '.card', =>
        h2 data.active.name
        @compose 'Start discussion', 'write', (=>
          @field 'Discussion', 'text', {maxlength:220}
        ), {club, parent:'root'}
        div '.row', =>
          @link 'Newest', club + '/new'
          @link 'Most upvoted', club + '/top'
          strong if data.sort is 'top' then 'By votes' otherwise 'By time'
      forEvery post in data.posts
        if post.parent is 'root'
          div '.card', {key:post.id}, => @thread post, data.posts

mount Lesson, document.querySelector('#app')
```

## 4 · Sort a lively conversation

Run `npm start` and reopen [the app](http://127.0.0.1:4635/). Click Refresh in another tab to fetch a change.

**On-screen proof** — Reply to a comment and change sort order. Keep the reply with its parent.

As Ren create Night walks. Click its name. Start “Meeting spot?” as post 1. Reply under 1 with “Library”, then under 1 again with “Clock tower”. Reply under 2 with “West steps”. Click ▲ on Library. Newest shows Clock tower first. Choose Most upvoted. Library rises, taking West steps with it. Add another top-level discussion to try the same sort on roots.

**Try this next** — Reorder two comments and follow the reply’s parent ID.

![Branch Club · proof](images/proof.png)

![Branch Club · newest](images/newest.png)

![Branch Club · collapsed](images/collapsed.png)

## 5 · Collapse one branch

**Collapse a thread without hiding its siblings.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

Click Collapse under Library. Only its descendants and reply field disappear. Clock tower stays visible. The closed list lives in page state and uses IDs, so sorting cannot transfer the hidden state to a sibling. Expand restores the branch and reloading clears the local fold.

</details>

## 6 · Keep siblings visible

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  waitForIt send ren, 'create', {name:'Night walks'}
  waitForIt send ren, 'create', {name:'Sketches'}
  write = (parent, text) -> send kai, 'write', {club:'1',parent,text}
  waitForIt write 'root', 'Meeting spot?'
  waitForIt write '1', 'Library'
  waitForIt write '1', 'Clock tower'
  waitForIt write '2', 'West steps'
  waitForIt send sol, 'write', {club:'2',parent:'2',text:'Wrong club'}, 404
  waitForIt send ren, 'vote', {id:'2'}
  waitForIt send ren, 'vote', {id:'2'}
  recent = waitForIt read kai, '1/new'
  top = waitForIt read kai, '1/top'
  siblings = (view) -> view.posts.filter((post) -> post.parent is '1').map((post) -> post.id)
  assert.deepEqual siblings(recent), ['3','2']
  assert.deepEqual siblings(top), ['2','3']
  assert.equal top.posts[0].voters.length, 1
  assert.equal top.posts.find((post) -> post.id is '4').parent, '2'
  present 'The library moves up and the west steps move with it.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4735 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4735/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
