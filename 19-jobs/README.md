# 19 · Build a Job Board in MambaScript

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Can a closed job still show up in search?**

Save a search on Monday. On Tuesday the perfect job is gone. What, exactly, did we save?

In **Fieldwork** we’ll work on **search filters**. Post an opening, search by role and filter for remote work. Close a listing when someone takes the job.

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

Visit [the local app](http://127.0.0.1:4619/). Pick Ren and look for the welcome card. Open a separate tab as Kai. **Switch** returns to the cast picker. Stop the server with Ctrl+C before changing the code. Stay in `work`. After editing, restart it with `npm start` and reload the page. It rebuilds the browser bundle each time.

The supplied `app.mamba` runs Wardell on loopback and hands each tab a short-lived classroom identity until the server restarts. Anybody here can play any role. Use invented details only. The token stays in session storage. SQLite reserves the write transaction before reading the JSON in its single data row. The server calls `edit` and commits the changed row. A thrown problem rolls the change back. This design keeps small local experiments easy to inspect. It loads the whole dataset into memory.

## 2 · Filter the open jobs

The URL describes a question. The board holds the current answer. Use the open flag in every query, then ask whether the role contains the search text and whether the work mode qualifies. Closing a listing keeps its record for later inspection.

Replace all of `rules.mamba` with the listing below. Begin with `seed`, the first page of data. Trace what `view` returns to the named player. Then read each write from the button’s action to its return message. `take` reads one required string from the request, trims it and checks its length. A rejected request must leave the next read unchanged.

```mamba
grab {problem} from '@codecomeup/wardell'
seed = -> {jobs: []}

view = (db, me, route) ->
  params = make URLSearchParams(route)
  q = params.get('role') or ''
  remote = params.get('remote') is 'yes'
  jobs = db.jobs.filter (job) ->
    matches = job.role.toLowerCase().includes q.toLowerCase()
    job.open and matches and (not remote or job.mode is 'Remote')
  {q, remote, jobs}

edit = (db, me, action, take) ->
  if action is 'post'
    mode = take 'mode'
    panic problem 400, 'Choose Remote or Local.' unless mode in ['Remote','Local']
    id = String(db.jobs.length + 1)
    db.jobs.unshift {id,role:take('role'),mode,open:yes,by:me}
    return 'Opening listed.'
  if action is 'close'
    job = db.jobs.find (item) -> item.id is take('id')
    panic problem 404, 'Opening missing.' unless job
    panic problem 403, 'Only the poster can close this.' unless job.by is me
    job.open = no
    return 'Position filled.'
  panic problem 400, 'Unknown action.'

share {seed, view, edit}
```

Run `npm test` now. The starter tests exercise the player picker, a protected read and an unknown action. Keep the starter page in place until those checks pass.

## 3 · Put a search in the address bar

Two forms share a screen. The first changes the board. The second changes the URL. URLSearchParams handles spaces and special characters. Repeating a search at the same address still needs a refresh because the hash did not change.

Replace `src/page.mamba` in full. The inherited `src/shell.mamba` handles the network calls. A link changes the part after # and reloads the view. A form built with `@compose` gathers named inputs. A button built with `@act` sends the provided fields. Both send a POST and fetch a fresh view after success. The build compiles sibling modules to JavaScript before bundling, hence the .js import.

```mamba
grab {mount} from '@codecomeup/kofu'
grab {div, p, h2, strong, span, img, a, button, form, input, label} from '@codecomeup/kofu/view'
grab Shell from './shell.js'

blueprint Lesson inheritsFrom Shell
  search: (event) =>
    event.preventDefault()
    params = make URLSearchParams(make FormData(event.target))
    location.hash = params.toString()
    @refresh()

  result: (job, me) ->
    div '.card', {key:job.id}, =>
      p '.tag', "#{job.mode} · #{job.by}"
      h2 job.role
      @act 'Close listing', 'close', {id:job.id} if job.by is me

  screen: (data, me, route) ->
    div '.split', =>
      div '.card', =>
        h2 'Hire a teammate'
        @compose 'Post opening', 'post', =>
          @field 'Job title', 'role'
          @field 'Remote or Local', 'mode'
      div '.stack', =>
        form '.card', {onsubmit:@search}, =>
          @field 'Find a role', 'role', {value:data.q, required:no}
          @field 'Remote only', 'remote', {type:'checkbox', value:'yes', checked:data.remote, required:no}
          div '.row', =>
            button 'Search'
            @link 'Clear', ''
        count = if data.jobs.length is 1 then '1 opening' otherwise "#{data.jobs.length} openings"
        p '.tag', count
        forEvery job in data.jobs
          @result job, me

mount Lesson, document.querySelector('#app')
```

## 4 · Close a listing while someone is reading

Run `npm start` and reopen [the app](http://127.0.0.1:4619/). Click Refresh in another tab to fetch a change.

**On-screen proof** — Filter to open remote roles, close one and run the search again.

Ren posts “Audio editor” with mode Remote, then “Audio producer” with mode Local. In Kai’s tab search audio and check Remote only. One match appears. Ren closes Audio editor. Rerun Search in Kai and read zero openings. Clear reveals the local job.

**Try this next** — Close a remote role and rerun the same search in another tab.

![Fieldwork · proof](images/proof.png)

![Fieldwork · filtered](images/filtered.png)

## 5 · Bookmark the search

**Bookmark the filtered search URL.**

Pause here. Predict which request changes the stored data, then try your answer in the browser.

<details>
<summary>Walk through the answer</summary>

Bookmark the address ending in #role=audio&remote=yes and open it in a fresh tab. Choose Sol. The saved filters return. The vacancy stays gone because every load runs the same test against today’s records.

</details>

## 6 · Reopen the old filter

Stop the server. Insert these lines in `test.mamba` directly above `regardless`, keeping the two-space indent. The helper `send` expects a successful response unless you give it a different status. `read` returns just the view for the chosen player. The tests run against a disposable in-memory database.

```mamba
  waitForIt send ren, 'post', {role:'Audio editor',mode:'Remote'}
  waitForIt send kai, 'post', {role:'Audio producer',mode:'Local'}
  waitForIt send kai, 'post', {role:'Reporter',mode:'Remote'}
  route = 'role=AUDIO&remote=yes'
  before = waitForIt read kai, route
  assert.equal before.jobs.length, 1
  waitForIt send kai, 'close', {id:'1'}, 403
  waitForIt send ren, 'close', {id:'1'}
  after = waitForIt read kai, route
  assert.equal after.jobs.length, 0
  all = waitForIt read kai
  assert.equal all.jobs.length, 2
  present 'The same search drops a closed role without dropping unrelated jobs.'
```

Run `npm test` and `npm run build`. Compare your three edited files to `../completed/` if a check fails. If a page seems stale, restart and reload it. If the first view fails after changing `seed`, stop and move `practice.sqlite` to a fresh backup name. The seed runs for a new database.

## Local deployment rehearsal and restore

Open a second terminal in the folder containing this guide, beside `work` and `completed`. Install the untouched answer there. This uses a second local port, its own practice file and the production browser bundle.

```sh
cd completed
npm ci
npm test
npm run build
LESSON_FILE=take-one.sqlite LESSON_PORT=4719 npm start
```

Open [the rehearsal copy](http://127.0.0.1:4719/), repeat the proof, stop with Ctrl+C and restart with the same command. Pick the same player again to verify persistence. For a fresh run, use a new file name. To restore the earlier take, stop and select the earlier file again. Keep this on localhost. Public use would require verified identities, access controls and operational safeguards beyond this lesson.
