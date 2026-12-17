# Frame Club

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

**Code Come Up · 30 · Build a YouTube-Style Video Site in MambaScript**

**Does Watch Later save another copy of the video?**

You put a clip in two playlists. A friend plays it from the catalog. Count how many movies exist on the server. We’ll make the answer visible by printing the same short ID wherever that clip appears.

![Frame Club in the browser](images/open.png)

## 01 / Set up the workshop

Upload short clips, choose thumbnails and search by title. Open a watch page and save a video to Watch Later.

Use Node 24, npm 11, Bash and a current desktop Chromium browser. Stay on this machine and use invented examples throughout. From the folder containing this guide, make a working copy. Choose a fresh folder name if `work` already exists.

~~~bash
cp -R starter work
cd work
npm ci && npm test && npm run build && npm start
~~~

Visit [http://127.0.0.1:4630/](http://127.0.0.1:4630/). Look for **Ready to build**. The first test only checks the HTML mount point. Stop the server with **Ctrl+C** and keep the terminal in `work`. For a quick demonstration you can instead run those npm commands inside `completed`.

Open `public/index.html` and find the empty div with ID `app`. The heading and artwork can load before the script does. Kofu mounts a component inside that div. Its `present` method describes the screen, and `@setState` asks Kofu to draw the changed parts. A fat arrow `=>` keeps `@` pointing at the component inside a callback.

Read the supplied `app.mamba`. Wardell runs on loopback and mounts the routes you register under `/api`. Each process starts empty. Keep one process running during the demonstration and use separate browser contexts for different people. Never expose this practice server to the public. It assumes trusted local participants and has no durable database.

Type the blocks in order with two spaces per indentation level. Keep blank lines between blocks. Save each file before moving on. The compiler writes JavaScript to `build/`, so browser imports point to `.js` while the tests load the original `.mamba` files. Leave generated files alone.

## 02 / Upload one clip

The starter raw-body middleware allows eight MiB. Keep a maximum of twelve records in memory. Use only your own trusted WebM clips. A four-byte signature is a basic format check and cannot guarantee that a video decodes. Restrict the thumbnail choice to the two bundled illustrations.

Replace the contents of **actions.mamba**.

~~~mamba
grab {randomBytes} from 'node:crypto'
grab {problem} from '@codecomeup/wardell'

token = -> randomBytes(16).toString 'hex'

install = (api, now) ->
  films = make Map()
  api.post '/films', (ctx) ->
    bytes = ctx.request.body
    unless Buffer.isBuffer(bytes) and bytes.subarray(0,4).toString('hex') is '1a45dfa3'
      panic problem 400, 'Choose a WebM clip.'
    title = String(ctx.query.title or '').trim()
    cover = ctx.query.cover
    unless title and title.length <= 60 and cover in ['Sunrise','Tide']
      panic problem 400, 'Check the title and cover.'
    panic problem 409, 'Catalog full. Restart the workshop.' if films.size >= 12
    id = token()
    metadata = {id, title, cover}
    films.set id, {metadata, bytes}
    metadata
~~~

## 03 / Separate browsing from playback

Each catalog row holds only the information needed to draw a card. The video bytes travel on the watch route when someone actually opens a film. Small clips are delivered whole, without range streaming or transcoding.

Append to **actions.mamba**.

~~~mamba
  api.get '/films', ->
    rows = Array.from films.values()
    {films:rows.map (row) -> row.metadata}

  api.get '/watch/:id', (ctx) ->
    row = films.get ctx.params.id
    panic problem 404, 'Film unavailable.' unless row
    ctx.response.set 'X-Content-Type-Options', 'nosniff'
    ctx.response.type('video/webm').send row.bytes

share install
~~~

## 04 / Trace the bytes

Send a synthetic header and some bytes to test transport. Check the catalog for accidental data duplication, then compare the playback response. We’ll verify actual decoding in the browser.

Replace the contents of **test.mamba**.

~~~mamba
grab assert from 'node:assert/strict'
grab createApp from './app.mamba'

clock = {ms:1000}
app = createApp {port:0}, (-> clock.ms)
attempt
  address = waitForIt app.start()
  root = "http://127.0.0.1:#{address.port}/api/"
  send = (path, data, status = 200, headers = {}) ->
    options = {headers}
    if data
      options.method = 'POST'
      if Buffer.isBuffer data
        headers['Content-Type'] = 'application/octet-stream'
        options.body = data
      otherwise
        headers['Content-Type'] = 'application/json'
        options.body = JSON.stringify data
    response = waitForIt fetch root + path, options
    result = waitForIt response.json()
    assert.equal response.status, status, "#{path} returned #{response.status}"
    result

  bytes = Buffer.from '1a45dfa3abc1', 'hex'
  item = waitForIt send 'films?title=Test&cover=Tide', bytes
  waitForIt send 'films?title=Fail&cover=Tide', Buffer.from('no'), 400
  list = waitForIt send 'films'
  assert.deepEqual list.films, [{title:'Test',cover:'Tide',id:item.id}]
  response = waitForIt fetch root + "watch/#{item.id}"
  result = waitForIt response.arrayBuffer()
  assert.deepEqual Buffer.from(result), bytes
  waitForIt send 'watch/unknown', nothing, 404
  present 'One film, one catalog record and a byte-for-byte match.'
regardless
  waitForIt app.stop()
~~~

Run `npm test`. Expect **One film, one catalog record and a byte-for-byte match.** The last assertion checks the file that came back. The browser exercise will separately check whether a real clip can play.

## 05 / Load the catalog and listen for navigation

The starter provides an ordinary video element. Change its URL when the hash points to a film. Leaving a watch page unloads its source. Browser Back and Forward follow exactly the same path as the links.

Replace the contents of **src/app.mamba**.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {section, div, span, strong, h2, p, a, form, label, input, button, img} from '@codecomeup/kofu/view'

request = (path, data, headers = {}) ->
  options = {headers}
  if data
    options.method = 'POST'
    if data instanceof File
      headers['Content-Type'] = 'application/octet-stream'
      options.body = data
    otherwise
      headers['Content-Type'] = 'application/json'
      options.body = JSON.stringify data
  response = waitForIt fetch "/api/#{path}", options
  result = waitForIt response.json()
  panic make Error(result.msg or 'Request failed.') unless response.ok
  result

player = document.querySelector 'video'
key = 'frame-club-v1'
empty = -> {later:[], favorites:[]}

blueprint Club inheritsFrom Komponent
  state: -> {films:[], lists:empty(), route:'', query:'', note:''}

  komponentDidMount: ->
    window.addEventListener 'hashchange', @navigate
    attempt
      data = waitForIt request 'films'
      lists = JSON.parse(localStorage.getItem(key)) or empty()
      @setState {films:data.films, lists}
      @navigate()
    onFail issue
      @setState {note:issue.message}

  navigate: =>
    route = location.hash.slice 1
    film = @state.films.find (row) -> row.id is route
    player.hidden = not film
    if film
      player.src = "/api/watch/#{film.id}"
    otherwise
      player.removeAttribute 'src'
      player.load()
    @setState {route, query:'', note:''}
~~~

## 06 / Keep bytes out of playlists

URLSearchParams escapes the title before we send the raw file. The save operation has no network request at all. Lists contain ID strings and the catalog holds the metadata. Publish a new object for each change.

Append to **src/app.mamba**.

~~~mamba
  upload: (event) =>
    event.preventDefault()
    formNode = event.target
    data = make FormData formNode
    query = make URLSearchParams {title:data.get('title'), cover:data.get('cover')}
    attempt
      film = waitForIt request "films?#{query}", data.get('clip')
      formNode.reset()
      @setState {films:@state.films.concat(film), note:'Uploaded. Search the catalog.'}
    onFail issue
      @setState {note:issue.message}

  store: (lists) ->
    attempt
      localStorage.setItem key, JSON.stringify(lists)
      @setState {lists, note:'Lists saved on this device.'}
    onFail
      @setState {note:'Check browser storage permissions.'}

  save: (name, id) ->
    lists = Object.assign {}, @state.lists
    if lists[name].includes id
      return @setState {note:'Already in this list.'}
    lists[name] = lists[name].concat id
    @store lists
~~~

## 07 / Offer a choice of covers

The two supplied SVG files stay beside the page. The server stores the selected name and the browser supplies the rest of the path. See how the two radio buttons share a name, so choosing one clears the other.

Append to **src/app.mamba**.

~~~mamba
  editor: ->
    form '.card', {onsubmit:@upload}, =>
      label =>
        span 'Title'
        input {name:'title', required:yes, maxlength:60}
      label =>
        span 'Short WebM · 8 MiB max'
        input {type:'file', name:'clip', required:yes, accept:'video/webm'}
      div '.grid', =>
        forEvery cover in ['Sunrise','Tide']
          label =>
            img {src:"./#{cover}.svg", alt:''}
            input {type:'radio', name:'cover', required:yes, value:cover}
            span cover
      button 'Upload'
~~~

## 08 / Use the hash as the page address

The watch page and both playlists use the same film IDs. Filter by membership first and then by title. An empty search string matches every title, which gives us a convenient starting state.

Append to **src/app.mamba**.

~~~mamba
  present: ->
    route = @state.route
    films = @state.films
    lists = @state.lists
    watched = films.find (film) -> film.id is route
    section =>
      div '.buttons', =>
        a {href:'#catalog'}, 'Catalog'
        a {href:'#later'}, "Watch Later (#{lists.later.length})"
        a {href:'#favorites'}, "Favorites (#{lists.favorites.length})"
        button '.light', {onclick: => @store empty()}, 'Clear lists'
      p {role:'status'}, @state.note
      if watched
        h2 watched.title
        p "Video ID · #{watched.id.slice(0,8)}"
        div '.buttons', =>
          button {onclick: => @save 'later', watched.id}, 'Watch Later'
          button {onclick: => @save 'favorites', watched.id}, 'Favorites'
      otherwise
        if route in ['later','favorites']
          films = films.filter (film) -> lists[route].includes film.id
        otherwise
          @editor()
        input {type:'search', key:route, 'aria-label':'Search', placeholder:'Search by title', oninput:(e) => @setState {query:e.target.value.toLowerCase()}}
        results = films.filter (film) => film.title.toLowerCase().includes @state.query
        p 'No matching films yet.' unless results.length
        div '.grid', =>
          forEvery film in results
            a '.card.stack', {href:"##{film.id}"}, =>
              img {src:"./#{film.cover}.svg", alt:film.cover}
              h2 film.title
              span "Video ID · #{film.id.slice(0,8)}"

mount Club, document.querySelector('#app')
~~~

## 09 / Put it on screen

~~~bash
npm test && npm run build && npm start
~~~

Return to [http://127.0.0.1:4630/](http://127.0.0.1:4630/) and refresh. If the old card is still visible, check that you saved `src/app.mamba` in `work`, stopped the previous server and rebuilt the bundle.

**Proof.** Search for an uploaded clip by title and find it again in Watch Later.

1. Choose the supplied **practice.webm** from the same folder as this guide. Give it the title **Count the beats**, choose the **Sunrise** thumbnail and upload. This is an original silent practice-tab recording from Take Two.
2. Search for **BEATS** and open the card. Play the video. Save it to **Watch Later** and **Favorites**, then click Watch Later again. Compare the IDs and counts.
3. Follow **Watch Later**, reload and open the saved video. The server catalog is visible from another browser profile. Its playlists start empty, since we keep each viewer’s IDs in that browser.

![Frame Club after the demonstration](images/proof.png)


## 10 / Take another pass

**Keep duplicate saves out of the list.**

Save twice from the watch page. The early return in `save` blocks a duplicate inside one list. Remove that guard briefly and follow the same steps to see the count grow. Restore the guard, clear lists, save once per list and verify that the same ID can legitimately belong to two different lists.

## 11 / Reset and rehearse the release

Use **Clear lists** to empty browser storage for this practice library. Restart Wardell to empty the catalog. Old playlist IDs that have no matching video are ignored. Use one editing tab per profile.

Stop the server. Preserve your experiment in `work`. From there, use a fresh staging folder for the reference release. Leave `completed` untouched.

~~~bash
cd ..
mkdir stage && cp -R completed/. stage/ && cd stage &&
npm ci && npm test && npm run build && npm start
~~~

Open [http://127.0.0.1:4630/](http://127.0.0.1:4630/) in a fresh browser context and repeat the proof. This is a Node deployment rehearsal. Keep app.mamba, actions.mamba, the built public folder and installed dependencies together. Restarting clears the server records. Finish with **Ctrl+C**. Nothing needs to leave loopback.
