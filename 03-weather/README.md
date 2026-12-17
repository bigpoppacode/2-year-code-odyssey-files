# Weather App

**[Starter](starter/) · [Completed project](completed/) · [All builds](../README.md)**

> **Two ways in.** For the full exercise, follow section 00 from an empty directory. To use the prepared workspace, read 00.1, then run the commands below from this guide’s folder. Use a fresh destination. This replaces the setup in 00.2 and 00.3.
>
> ~~~bash
> cp -R starter weather
> cd weather
> npm ci
> npm test && npm run build && npm start
> ~~~
>
> Visit http://127.0.0.1:4365/ and press **Make a prediction**. Stop with Ctrl+C. Start section 01 from inside `weather`. When a step says to create a file that already exists, replace the starter contents completely. Keep any code the guide tells you to append. The starter test only checks the installation.

**Code Come Up · Build 03 · Look up a city and see the next five days in MambaScript and Kofu**

I’m packing for Springfield. I’ve got room for one jacket. I type the city into my weather app, and it gives me an answer right away.

There’s a problem. I never told it which Springfield.

![Search results for Springfield include Missouri, Illinois, Massachusetts and five other states.](images/cities.png)

Imagine you’re headed to Illinois and the app silently picks the first result in this picture. The temperature could be right, the five-day forecast could be right, and you could still pack the wrong jacket.

You’ll build a city picker, fetch a forecast for the place the traveler chooses and switch between Celsius and Fahrenheit without making another request. By the end, you’ll be able to tell the difference between “no such place,” “the network failed” and “it’s zero degrees outside.”

## 00 / Before you begin

### 00.1 / Set up the tools

You’ll need a Linux terminal with Bash, Node.js 24, npm 11, Python 3 for a static preview, a current browser and a code editor. I rehearsed with Node 24.13.0 and npm 11.6.2. The MambaScript and Kofu extensions in VS Code are optional.

~~~bash
node --version
npm --version
python3 --version
~~~

Install any missing tools before starting. You’ll need internet access for installation and live city searches. After you build the app, **Use sample** works with the server running locally and no outside connection. It shows invented temperatures for a fixed week so two learners can compare screens.

Look at the Springfield list. How could you tell which forecast you were about to open if the city names were identical?

### 00.2 / Start in an empty folder

Open a terminal in a parent directory that doesn’t already contain `weather`. Run this block once. Bash follows each `&&` only if the previous command succeeded.

~~~bash
mkdir weather &&
cd weather &&
npm init -y &&
npm install --save-exact mambascript@2.0.4 @codecomeup/kofu@2.0.4 esbuild@0.25.12 &&
mkdir src public &&
printf 'node_modules/\nbuild/\npublic/weather.js\n' > .gitignore
~~~

Open the **weather** folder in your editor. Run the remaining local commands from there. Keep both package files so another person can install the same dependencies with `npm ci`.

### 00.3 / Name the three commands

~~~bash
npm pkg set 'scripts.test=mamba --strict test.mamba' 'scripts.build=mamba --strict -c --esm src/forecast.mamba src/weather.mamba -o build && esbuild build/weather.js --bundle --minify --outfile=public/weather.js' 'scripts.start=esbuild --servedir=public --serve=127.0.0.1:4365'
npm pkg get scripts
~~~

Look for `test`, `build` and `start`. Wait until you’ve written the files before running them. The tests use a small forecast we control. The build compiles two MambaScript files to JavaScript, then bundles them with Kofu. The local server gives your browser the finished page.

Here’s what the project will look like after the first build.

~~~text
weather/
  package.json
  package-lock.json
  .gitignore
  src/
    forecast.mamba    ← dates, temperatures and requests
    weather.mamba     ← search form and results
  test.mamba          ← repeatable checks
  build/
    forecast.js       ← generated
    weather.js        ← generated
  public/
    index.html
    style.css
    weather.js        ← generated bundle
~~~

## 01 / Get the numbers right

### 01.1 / Give a reading its unit

Start with a small question. Is zero cold? In Celsius, water freezes around zero at ordinary pressure. In Fahrenheit that same temperature is 32. A number without a unit is a lousy answer.

Create **src/forecast.mamba**. This is the first of three blocks for this file. Use two spaces for each level of indentation.

~~~mamba
# Display a rounded number. Keep the original Celsius reading intact.
degrees = (c, unit) ->
  return '—' unless Number.isFinite c
  value = if unit is 'F' then c * 9 / 5 + 32 otherwise c
  "#{Math.round(value)}°#{unit}"

# Keep the calendar day the city received, even across time zones.
dayLabel = (iso) ->
  date = make Date "#{iso}T00:00:00Z"
  date.toLocaleDateString 'en-US', {weekday: 'short', month: 'short', day: 'numeric', timeZone: 'UTC'}

placeLabel = (city) ->
  [city.name, city.admin1, city.country].filter(Boolean).join ', '
~~~

`Number.isFinite` accepts zero. A check like `unless c` would treat zero as missing. If the service sends a missing reading we show a dash. Convert the original reading before rounding it. Take 1.4°C. That’s 34.52°F, which displays as 35°F. If you round to 1°C first, you get 33.8°F and display 34°F. We’ll test that one-degree difference.

`dayLabel` keeps a calendar date on its intended day. Imagine it’s January 7 in the city you searched for. A laptop in another time zone might display midnight UTC as January 6. We use UTC on both ends only to format the date label. The forecast service tells us which dates belong to the city.

### 01.2 / Run the helpers by themselves

Temporarily append these lines at the left margin of **src/forecast.mamba**.

~~~mamba
present degrees(0, 'F')
present degrees(nothing, 'C')
present dayLabel('2027-01-07')
present placeLabel({name: 'Springfield', admin1: 'Illinois'})
~~~

Save and run this command.

~~~bash
npx --no-install mamba --strict src/forecast.mamba
~~~

Expect these four lines.

~~~text
32°F
—
Thu, Jan 7
Springfield, Illinois
~~~

Change the first temperature to `-40` and try both units. You should get the same number with different unit labels. Delete the four temporary lines, then save.

### 01.3 / Turn three lists into five rows

Today is Wednesday in our sample. A traveler asks about the **next five days**. Should Wednesday count? We’ll show today’s current temperature at the top and start the five rows on Thursday.

![The sample includes six dates. January 6 is today. Index 1 combines January 7, a low of minus 3 and a high of 5.](images/days.svg)

Append the second block to **src/forecast.mamba**. Start at the left margin with a blank line above it.

~~~mamba
# Fixed classroom data. Row zero is today.
sample =
  timezone: 'America/Chicago'
  current: {time: '2027-01-06T09:00', temperature_2m: 0}
  daily:
    time: ['2027-01-06','2027-01-07','2027-01-08','2027-01-09','2027-01-10','2027-01-11']
    temperature_2m_min: [-4, -3, -6, 0, -1, 2]
    temperature_2m_max: [4, 5, 1, 8, 6, 10]

unpack = (data) ->
  {current, daily, timezone} = data
  unless current?.time and timezone and daily?.time?.length >= 6
    panic make Error 'Incomplete forecast'
  days = []
  forEvery i in [1..5]
    days.push
      date: dayLabel daily.time[i]
      low: daily.temperature_2m_min[i]
      high: daily.temperature_2m_max[i]
  {days, now: current.temperature_2m, time: current.time.replace('T', ' '), timezone}
~~~

`sample` is a fixture, a small set of known inputs you can use again and again. The live service returns a similar shape. The dates, lows and highs come in separate lists. Match them by position. At index 1, January 7 belongs with −3 and 5. At index 2, January 8 belongs with −6 and 1.

`[1..5]` includes both endpoints. If you start at 0 instead, you’ll show today and lose Monday, or show six rows if you keep the same endpoint. The tests will catch either mistake.

## 02 / Ask for the right city

### 02.1 / Make two requests

![A search for Springfield branches into Illinois and Missouri. Only the chosen coordinates go into the weather request.](images/places.svg)

The first request is called **geocoding**. It turns the words you typed into possible places. Each choice has a latitude and longitude, a pair of numbers that identifies a spot on the map. The second request asks for weather at that spot. Keep the coordinates the service gave you even when you shorten the display label.

Append the last block to **src/forecast.mamba** and save.

~~~mamba
# A failed HTTP response still resolves fetch. Check the status first.
readJSON = (url) ->
  response = waitForIt fetch url, {signal: AbortSignal.timeout(10000)}
  panic make Error "HTTP #{response.status}" unless response.ok
  response.json()

searchURL = (query) ->
  name = encodeURIComponent query.trim()
  "https://geocoding-api.open-meteo.com/v1/search?name=#{name}&count=8&language=en"

forecastURL = (city) ->
  root = 'https://api.open-meteo.com/v1/forecast'
  coords = "latitude=#{city.latitude}&longitude=#{city.longitude}"
  fields = 'current=temperature_2m&daily=temperature_2m_max,temperature_2m_min'
  "#{root}?#{coords}&#{fields}&timezone=auto&forecast_days=6"

share {degrees, dayLabel, placeLabel, sample, unpack, readJSON, searchURL, forecastURL}
~~~

An API is a way for programs to ask each other for information. Here we send a URL and expect JSON, a text format for lists, numbers and named fields. `readJSON` waits for the response and checks its status. A server can reply with an error page. That’s a reply, so `fetch` can succeed even when the status says the request failed.

- `encodeURIComponent` keeps a space or an ampersand inside the search term. Trimming first lets someone paste a name with extra spaces.
- `timezone=auto` asks for dates in the selected place. `forecast_days=6` includes today, leaving the next five for our list.
- `AbortSignal.timeout(10000)` gives each request ten seconds. If it fails, press Search again or choose Use sample.
- The unit switch works locally. We retain the original Celsius values so switching back and forth never piles up rounding errors.

You can inspect the [Springfield search](https://geocoding-api.open-meteo.com/v1/search?name=Springfield&count=8&language=en) and an [Illinois forecast](https://api.open-meteo.com/v1/forecast?latitude=39.80172&longitude=-89.64371&current=temperature_2m&daily=temperature_2m_max,temperature_2m_min&timezone=auto&forecast_days=6) in separate tabs. Look for `results` in the first and `current` and `daily` in the second. The order and temperatures can change.

**Before sharing your build.** The [Open-Meteo geocoding guide](https://open-meteo.com/en/docs/geocoding-api) describes the place fields and credits GeoNames. The [forecast guide](https://open-meteo.com/en/docs) explains the weather fields and units. The free API is for noncommercial use and its [terms](https://open-meteo.com/en/terms) list educational content as an example. Check the terms for your use before launching a commercial service. Keep the credits visible. Never put a private API key in this browser bundle.

### 02.2 / Catch a mistake before the browser does

Create **test.mamba** next to `package.json`. The test takes the URLs apart so we can check their meaning without sending any requests.

~~~mamba
grab assert from 'node:assert/strict'
grab {degrees, placeLabel, sample, unpack, searchURL, forecastURL} from './src/forecast.mamba'

assert.equal degrees(0, 'F'), '32°F'
assert.equal degrees(-40, 'F'), '-40°F'
assert.equal degrees(1.4, 'F'), '35°F'
assert.equal degrees(nothing, 'C'), '—'
present 'Units passed'

report = unpack sample
assert.equal report.now, 0
assert.equal report.days.length, 5
assert.deepEqual report.days[0], {date: 'Thu, Jan 7', low: -3, high: 5}
assert.equal report.days[4].date, 'Mon, Jan 11'
assert.throws (-> unpack {}), /Incomplete forecast/
present 'Dates and temperatures passed'

city = {name: 'Springfield', admin1: 'Illinois', latitude: 39.8, longitude: -89.64}
assert.equal placeLabel(city), 'Springfield, Illinois'
lookup = make URL searchURL('  A & B  ')
assert.equal lookup.searchParams.get('name'), 'A & B'
params = (make URL forecastURL(city)).searchParams
assert.equal params.get('longitude'), '-89.64'
assert.equal params.get('latitude'), '39.8'
assert.equal params.get('forecast_days'), '6'
assert.equal params.get('timezone'), 'auto'
present 'Locations and URLs passed'
~~~

~~~bash
npm test
~~~

Look for all three lines below the npm heading.

~~~text
Units passed
Dates and temperatures passed
Locations and URLs passed
~~~

**Make a test fail.** Change `[1..5]` in `src/forecast.mamba` to `[0..4]`. Run `npm test`. The count is still five, yet the first row now reads Wednesday, January 6. Find the difference in the assertion output. Restore `[1..5]` and run the tests again.

## 03 / Give the traveler a choice

### 03.1 / Give Kofu a home

Create **public/index.html**.

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Weather App · Code Come Up</title>
  <link rel="icon" href="data:,">
  <link rel="stylesheet" href="./style.css">
  <script src="./weather.js" defer></script>
</head>
<body>
  <div id="app"></div>
</body>
</html>
~~~

The deferred script waits until the browser has parsed the page. The element with ID `app` will be there when Kofu needs it.

### 03.2 / Connect the form and the forecast

Read `@state` as “this component’s state.” A thin arrow (`->`) defines an ordinary function. When you call `@begin()`, the component is the receiver. A thick arrow (`=>`) keeps that connection even if another piece of code calls the function later. Look for `onsubmit: @search` below. The browser calls that handler, and `@begin` inside it still belongs to Weather.

Create **src/weather.mamba**. Read it once for the path from `search` to `selectCity`. Then come back to `begin`. The tests load the MambaScript source directly. This file imports `./forecast.js` because the build places the compiled modules side by side.

~~~mamba
grab {Komponent, mount} from '@codecomeup/kofu'
grab {main, h1, h2, div, p, span, button, form, label, input, a, strong} from '@codecomeup/kofu/view'
grab {degrees, placeLabel, sample, unpack, readJSON, searchURL, forecastURL} from './forecast.js'

blueprint Weather inheritsFrom Komponent
  state: -> {unit: 'C', note: 'Try Springfield or use the sample.', cities: [], report: nothing}

  # Only the newest request can change the screen.
  begin: (note) ->
    @ticket = (@ticket or 0) + 1
    @setState {note, report: nothing, cities: []}
    @ticket

  search: (event) =>
    event.preventDefault()
    fields = make FormData event.target
    query = fields.get('city').trim()
    return @begin('Enter at least two characters.') if query.length < 2
    ticket = @begin "Searching for #{query}…"
    attempt
      data = waitForIt readJSON searchURL(query)
      return unless ticket is @ticket
      cities = data.results or []
      note = if cities.length then 'Which place did you mean?' otherwise 'No match. Check the spelling or try a nearby city.'
      @setState {cities, note}
    onFail
      @setState {note: 'City search failed. Press Search again or use the sample.'} if ticket is @ticket

  selectCity: (city) ->
    title = placeLabel city
    ticket = @begin "Loading #{title}…"
    attempt
      data = waitForIt readJSON forecastURL(city)
      return unless ticket is @ticket
      @setState {title, report: unpack(data), note: 'Live forecast · Open-Meteo'}
    onFail
      @setState {note: 'Forecast unavailable. Search again or use the sample.'} if ticket is @ticket

  preview: =>
    @begin 'Sample · invented temperatures'
    @setState {title: 'Springfield, Illinois', report: unpack(sample)}

  choice: (city) ->
    button '.place', {onclick: => @selectCity city}, =>
      strong placeLabel(city)
      span "#{city.latitude}, #{city.longitude}"

  reading: (report) ->
    unit = @state.unit
    div '.card', =>
      h2 @state.title
      p '.time', "#{report.time} · #{report.timezone}"
      div '.current', =>
        strong degrees(report.now, unit)
        div '.switch', =>
          forEvery scale in ['C', 'F']
            @unitButton scale
      p '.heading', 'Next five days'
      forEvery day in report.days
        div '.row', =>
          strong day.date
          span '.low', "Low #{degrees(day.low, unit)}"
          span '.high', "High #{degrees(day.high, unit)}"

  unitButton: (unit) ->
    chosen = String(@state.unit is unit)
    button {'aria-pressed': chosen, onclick: => @setState {unit}}, "°#{unit}"

  present: ->
    main =>
      p '.brand', 'CODE COME UP   /   03'
      h1 'Weather App'
      form {onsubmit: @search}, =>
        label {for: 'city'}, 'City or town'
        div '.controls', =>
          input {id: 'city', name: 'city', placeholder: 'Springfield', maxlength: 80}
          button '.search', 'Search'
      div '.info', =>
        p {role: 'status'}, @state.note
        button '.sample', {onclick: @preview}, 'Use sample'
      forEvery city in @state.cities
        @choice city
      @reading @state.report if @state.report
      p '.credits', ->
        a {href: 'https://open-meteo.com/'}, 'Weather data by Open-Meteo'
        span ' · '
        a {href: 'https://www.geonames.org/'}, 'Places by GeoNames'

mount Weather, document.querySelector('#app')
~~~

The browser normally navigates away when you submit a form. `preventDefault()` keeps the page open. `event.target` gives us the submitted form. `FormData` reads the input named `city`. Pressing Enter in the field and clicking Search follow the same path.

Kofu calls `present` to describe the screen. `@setState` updates the fields we send it. Choosing a city removes the list while the forecast loads. The unit button changes only `unit`, so `reading` can use the report we already downloaded.

### 03.3 / Keep a slow response from winning

Imagine you ask for Springfield, then remember you’re headed to Atlanta. The Atlanta answer comes back first. Which city should stay on screen when Springfield finally arrives?

~~~text
You submit Springfield    ticket 1  ────────────────────→ arrives last
You submit Atlanta        ticket 2  ─────→ show Atlanta        │
Latest ticket is still 2. Ignore the reply marked 1.  ←────────┘
~~~

`begin` hands out the next number and clears the previous results. Each request remembers its own number. Before updating the page, it compares that number with `@ticket`. The same rule applies when an older request fails. Choosing **Use sample** also changes the number. A late live response can’t overwrite your classroom example.

Read more about [waiting for a result](https://mambascript.org/docs/basics/waitforit/), [handling failures](https://mambascript.org/docs/basics/attempt-onfail/), [Kofu components](https://kofu.codecomeup.com/docs/components/) and [form events](https://kofu.codecomeup.com/docs/events/).

### 03.4 / Make a forecast easy to scan

Create **public/style.css**. The date, low and high each get their own column. The words Low and High are still there if you can’t distinguish the colors.

~~~css
* { box-sizing: border-box }
body {
  margin: 0; background: #0d0d12; color: #fff6e3;
  font: 16px/1.45 system-ui; min-height: 100vh;
}
main { width: min(92vw, 620px); margin: auto; padding: 32px 0 }
p, h1, h2 { margin: 0 }
.brand, .heading { color: #ffda76; font: bold 12px monospace; letter-spacing: .16em; text-transform: uppercase }
h1 { font-size: 42px; letter-spacing: -.04em; margin-bottom: 14px }
label, .time, .credits { font-size: 14px; color: #c5c4ce }
input, button { font: inherit; color: inherit; padding: 12px; border-radius: 12px }
input { flex: 1; min-width: 0; background: #14141e; border: 1px solid #535462 }
button { cursor: pointer; background: #242532; font-weight: 650; border: none }
button:hover { filter: brightness(1.22) }
:focus-visible { outline: 2px solid white; outline-offset: 2px }
.search, [aria-pressed=true] { background: #ffda76; color: #211907 }
.controls, .current, .info, .place {
  display: flex; align-items: center; justify-content: space-between; gap: 10px;
}
.controls { margin-top: 6px }
.info { font-size: 14px; color: #e4e3eb; margin: 10px 0 }
.sample { background: transparent; color: #ffda76; white-space: nowrap; padding-inline: 2px }
.place { width: 100%; margin: 8px 0; text-align: left; flex-wrap: wrap }
.place span { color: #96e6dc; font: 14px monospace }
.card {
  padding: 24px; border: 1px solid #484957; border-radius: 24px;
  background: radial-gradient(ellipse at top right, #393247, transparent 60%), #191923;
}
h2 { font-size: 24px; letter-spacing: -.02em }
.time { margin-top: 4px }
.current { margin: 12px 0 22px }
.current strong { font-size: clamp(44px, 10vw, 72px); letter-spacing: -.05em }
.switch { display: flex; gap: 5px }
.switch button { min-width: 46px }
.heading { margin-bottom: 10px }
.row {
  display: grid; grid-template-columns: 1.2fr 1fr 1fr; padding: 13px 0;
  border-top: 1px solid #ffffff25; font-variant-numeric: tabular-nums;
}
.row span { text-align: right }
.low, a { color: #96e6dc }
.high { color: #ffda76 }
.credits { text-align: center; margin-top: 22px }
@media (max-width: 480px) {
  main { padding: 18px 0 }
  .card { padding: 15px }
  h2 { font-size: 20px }
  .row, .time, .credits { font-size: 13px }
  .row { padding: 11px 0 }
}
~~~

### 03.5 / Start the app

~~~bash
npm test && npm run build && npm start
~~~

Leave that terminal running. Visit [127.0.0.1:4365](http://127.0.0.1:4365/). You should see an empty field with Springfield as a hint. Type the name yourself when you’re ready to search. After changing MambaScript, run `npm run build` in a second terminal inside `weather` and refresh the browser.

![Weather App at startup. An empty city field, Search and Use sample are available.](images/start.png)

## 04 / Try the reveal

### 04.1 / Get a predictable result first

Click **Use sample**. Look for the label **Sample · invented temperatures**. You should see 0°C and a Thursday low of −3°C, with Monday at the bottom.

![Sample readings for Springfield, Illinois with five rows starting on Thursday.](images/sample.png)

Before you click °F, predict what will happen to the zero. Now switch. The large number should be 32°F and Thursday’s low should be 27°F. Narrow your browser to 375 pixels and check the five rows again.

![The same five dates in Fahrenheit on a phone-sized screen.](images/phone.png)

### 04.2 / Pick the right Springfield

Switch back to **°C**. Type `Springfield` and press Enter. Find the state you want in the results. To match the example, pick **Illinois**. If the service changes the order, choose by the label. The point of the picker is that position alone can’t tell you which place you’re going to.

![A captured live forecast for Springfield, Illinois. The next five days start the day after the city timestamp.](images/live.png)

Your numbers will vary. Check the place name, the city’s local timestamp and the five dates. The first date should be the day after the timestamp. Switch to Fahrenheit and back. The dates should stay put. To prove this in practice, open your browser’s Network panel, clear its request list and switch units. You should see no new forecast request.

### 04.3 / Tell three different stories

Try each case separately.

| What you do | What should happen |
| --- | --- |
| Submit a single letter or just spaces | The app asks for at least two characters. No lookup goes out. |
| Search for `zzzzxyq999999` | A successful search with no matches offers a spelling tip. |
| Use the browser’s Network panel to go offline, then submit `Atlanta` | The app says the search failed. Click **Use sample** without refreshing. The fixed example should still work. |

![A successful search returns no matching locations and suggests checking the spelling.](images/empty.png)

![A failed city search offers a retry or the local sample.](images/retry.png)

Switch the Network panel back to **Online** or **No throttling** before continuing. For another failure case, load a city list while online, go offline, then choose a city. The message should identify the forecast as the failed step. Restore the connection afterward.

### 04.4 / Practice with a real change

The traveler decides to stay for three days. Can you shorten the list and still start tomorrow? Try it before reading the next paragraph.

**Check your work.** In `src/forecast.mamba` replace `[1..5]` with `[1..3]`. In `src/weather.mamba` change the heading to `Next three days`. Keeping the six-day request for now lets the original data checks stay in place. Run `npm test`. It should fail because you changed the promise.

In **test.mamba** change the length expectation to 3. Replace the final date check with this line.

~~~mamba
assert.equal report.days[2].date, 'Sat, Jan 9'
~~~

Run `npm test && npm run build`, refresh and load the sample. Check Thursday through Saturday. Restore the five-day loop, heading, length and Monday assertion before deploying. Rebuild and check the sample again.

## 05 / Ship the weather app

### 05.1 / Rehearse from a clean directory

Stop the local server with **Ctrl+C**. Save all files. From the project root, run this block in Bash. It copies only the three files your browser needs to a new, temporary folder and starts a second server there.

~~~bash
npm test && npm run build &&
preview=$(mktemp -d) &&
cp public/index.html public/style.css public/weather.js "$preview/" &&
ls -1 "$preview" &&
python3 -m http.server 4366 --bind 127.0.0.1 --directory "$preview"
~~~

Visit [127.0.0.1:4366](http://127.0.0.1:4366/) and load the sample. Switch from 0°C to 32°F, then search for Springfield while online. Check that the three-file preview can show both kinds of data. Stop the server with **Ctrl+C**.

### 05.2 / Put it on a server

For a public URL, use a **new hostname** you control, pointed at a Linux VM with SSH access, sudo, Nginx, Certbot and its Nginx plugin already set up. Allow HTTP and HTTPS to reach that VM. If you already have a static host, upload the same three files together to its document root and skip to the next check.

On your **computer**, replace the two example values below. Use a host without an existing weather directory or site configuration. Keep credentials private.

~~~bash
remote='your-user@your-server'
site='weather.example.com'
ssh "$remote" "mkdir weather-upload" &&
scp public/index.html public/style.css public/weather.js "$remote:weather-upload/" &&
ssh -t "$remote" "sudo mkdir /var/www/$site && sudo install -m 644 weather-upload/* /var/www/$site/"
~~~

If either directory exists, stop and inspect it. The commands assume a fresh destination. Now connect to the VM.

~~~bash
ssh "$remote"
~~~

On the **VM**, enter the same real hostname again. These commands assume the Debian or Ubuntu Nginx layout with `sites-enabled` included. This block listens for IPv4 traffic. If your hostname also has an AAAA record pointing here, add `listen [::]:80;` directly below `listen 80;` on an IPv6-enabled host. The backslashes preserve the Nginx variables when Bash writes the file.

~~~bash
site='weather.example.com'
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

Wait for a successful configuration test and reload. Verify that the HTTP page shows **Weather App** before requesting HTTPS. Complete the Certbot prompts privately.

~~~bash
page=$(curl -fsS "http://$site/") &&
grep -F '<title>Weather App · Code Come Up</title>' <<<"$page" &&
sudo certbot --nginx -d "$site"
~~~

### 05.3 / Check the URL a viewer will use

From any Bash terminal with curl, set `site` to the actual hostname serving your files. This works for the VM and for a static host serving from the site root. If you used a subfolder, include it after the hostname. Leave off the trailing slash.

~~~bash
site='weather.example.com'
curl -fsSI "https://$site/"
curl -fsSI "https://$site/style.css"
curl -fsSI "https://$site/weather.js"
~~~

Expect a 200 response for each file. Open your actual HTTPS address on a phone using mobile data. Check the fixed sample before searching for a real place. Pick your destination by name, read the timestamp and switch units. Finish the video by asking the viewer to find a second city with the same name and compare tomorrow’s high.

## 06 / If you get stuck

| Symptom | What to check |
| --- | --- |
| The terminal cannot find a file | Run `pwd`. The folder should contain `package.json`, `src` and `test.mamba`. |
| The page is blank | Check the browser console, the `app` element and the request for `weather.js`. Save, build and refresh. |
| I see a dash instead of zero | Use `Number.isFinite`. Test both zero and `nothing` with the temporary probe in 01.2. |
| My dates start a day early | Confirm the loop starts at 1 and the label uses UTC for both parsing and formatting. |
| My live city search fails | Restore the connection, try the linked search directly and inspect the HTTP status. With a 429 response, pause requests and use the sample. |
| My city list works but its forecast fails | Inspect the second request for latitude, longitude, daily fields, `timezone=auto` and six days. |
| A previous city replaces my new choice | Check the ticket after each wait and in both failure handlers. |

**Take this to your next build.** When a search brings back two people with the same name, how will you tell them apart before loading either profile?
