# 25 · Build a Dating App in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**If I like someone, can I message them right away?**

Sketch Ren → Kai on a sticky note. Cover it with a finger. Can you still prove that Kai wants to talk?

In **Second Hello** we’ll work on **mutual matches**. Browse fictional profiles and choose who you like. Switch accounts to see how a mutual like unlocks a conversation.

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

Visit [the local app](http://127.0.0.1:4625/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Check both directions

Give every like a direction. A shared predicate checks both directions and both block possibilities. Use the same predicate for reading and writing. Otherwise a hidden button might still have a working endpoint.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
people = [{name:'Ren',bio:'31 · Makes tiny ceramic houses'}, {name:'Kai',bio:'29 · Always skips to the bridge'}, {name:'Sol',bio:'34 · Collects train maps'}]
seed = -> {likes:[], blocks:[], messages:[]}

pair = (db, me, other) ->
  outward = me + '/' + other
  inward = other + '/' + me
  blocked = db.blocks.includes(outward) or db.blocks.includes(inward)
  liked = db.likes.includes outward
  matched = not blocked and liked and db.likes.includes(inward)
  {outward, inward, blocked, liked, matched}

view = (db, me, route) ->
  profiles = []
  forEvery person in people
    if person.name isnt me
      status = pair db, me, person.name
      messages = []
      if status.matched
        messages = db.messages.filter (item) -> item.direction in [status.outward,status.inward]
      unless status.blocked
        profiles.push {person, liked:status.liked, matched:status.matched, messages}
  {profiles}

edit = (db, me, action, take) ->
  name = take 'name'
  unless name isnt me and people.some((person) -> person.name is name)
    panic problem 400, 'Choose another profile.'
  status = pair db, me, name
  panic problem 403, 'Unavailable.' if status.blocked
  if action is 'like'
    db.likes.push status.outward unless status.liked
    return 'Like saved.'
  if action is 'block'
    db.blocks.push status.outward
    return 'Profile hidden. Chat closed.'
  if action is 'message'
    panic problem 403, 'A mutual like is required.' unless status.matched
    db.messages.push {direction:status.outward, by:me, text:take('text')}
    return 'Message sent.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Only offer chat after a match

The first like updates the sender’s card. Kai’s view reveals nothing about an incoming one-sided like. A matched card gets a form and the matching messages. With only three fictional adults we can read every pair by hand.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  profile: (card) ->
    name = card.person.name
    div '.card', {key:name}, =>
      h2 name
      p card.person.bio
      if card.matched
        p '.tag', 'Matched · chat open'
        forEvery item in card.messages
          p '.bubble', "#{item.by} · #{item.text}"
        @compose 'Send', 'message', (=> @field "Message #{name}", 'text'), {name}
      else if card.liked
        strong 'Liked · waiting for a match'
      otherwise
        @act "Like #{name}", 'like', {name}
      @act "Block #{name}", 'block', {name}

  screen: (data, me, route) ->
    div '.paper', =>
      p '.tag', 'Fictional adults / classroom demo'
      h2 'Two likes open a chat.'
      p 'Blocking hides both profiles from each other for this exercise.'
    div '.tiles', =>
      forEvery card in data.profiles
        @profile card
    p 'No profiles available.' unless data.profiles.length

mount Lesson, document.querySelector('#app')
```

This classroom picker lets anyone assume any role. Keep all profiles and messages fictional. A real service would also need verified accounts, moderation, reporting and data retention policies.

## 4 · Try a one-sided introduction

Run `npm start` and reopen [the app](http://127.0.0.1:4625/). Wait for the next automatic check after another player acts.

**On-screen proof** — Use two fictional accounts. Show chat becoming available only after the second like.

Open Ren and Kai. Like Kai as Ren. Look for the waiting message and the absence of a Send button. Like Ren as Kai. Send “Tea on Sunday?” from Ren. Watch Kai’s card update. Open Sol to check the text stays out of that view.

**Try this next** — Draw the second arrow only when the other person likes back.

![Second Hello · proof](images/proof.png)

![Second Hello · waiting](images/waiting.png)

![Second Hello · blocked](images/blocked.png)

## 5 · Block a former match

**Make a block close access to the conversation.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

Use Block Ren as Kai. Both cards disappear on the next read. A stale message request now receives 403 from either side. Blocking removes access and leaves the stored history intact. Start with a fresh database to replay the match.

</details>

## 6 · Check access after the block

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  waitForIt send ren, 'like', {name:'Ren'}, 400
  waitForIt send ren, 'like', {name:'Kai'}
  waitForIt send ren, 'message', {name:'Kai',text:'Hi'}, 403
  before = waitForIt read kai
  assert.equal before.profiles[0].matched, no
  waitForIt send kai, 'like', {name:'Ren'}
  waitForIt send ren, 'message', {name:'Kai',text:'Hi'}
  after = waitForIt read kai
  assert.equal after.profiles[0].messages[0].text, 'Hi'
  other = waitForIt read sol
  assert.equal other.profiles[0].messages.length, 0
  waitForIt send kai, 'block', {name:'Ren'}
  waitForIt send ren, 'message', {name:'Kai',text:'Again'}, 403
  waitForIt send kai, 'message', {name:'Ren',text:'Again'}, 403
  closed = waitForIt read ren
  assert.equal closed.profiles.length, 1
  assert.equal closed.profiles[0].person.name, 'Sol'
  present 'One arrow waits. Two unlock chat. Either block closes both directions.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4725 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4725/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
