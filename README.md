# Oche Darts Scorer (free version): getting it on Google Play

This is the free, no-running-costs version. Everything runs on the phone: there's no server, no API key and no bill, however many people use it.

**What's in here**

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.json`, `icons/` | App name, colours and icon, used by Android |
| `sw.js` | Offline support, so it works with no signal in the pub |
| `privacy.html` | Privacy policy page (Google Play requires one) |
| `.well-known/assetlinks.json` | Proves the app and website belong together (filled in at step 4) |
| `.nojekyll` | Stops GitHub hiding the `.well-known` folder |

**Costs:** Google Play developer account, one-off $25. GitHub Pages hosting is free. Nothing else.

**Before you start, two settings at the top of `index.html`:**
```js
const APP_NAME='Oche';
const DONATE_URL='';
```
- `APP_NAME` is the name shown on the home screen. Other darts apps already use "Oche", so pick your own name and also change it in `manifest.json` (`name` and `short_name`) and the `<title>` line.
- `DONATE_URL` is optional. Put a Ko-fi, Buy Me a Coffee or PayPal.me link in the quotes and a "Buy me a pint" button appears. Leave it empty to hide it.

Also open `privacy.html` and replace `YOUR-EMAIL-HERE` with a contact email.

---

## Step 1: Put the app online (GitHub Pages)

1. Make a free account at github.com.
2. Create a new **public** repository named exactly **`YOURUSERNAME.github.io`**.
   Android needs the `.well-known` folder at the very root of the website, and only this repo name gives you that.
3. Upload everything in this folder. Make sure `.nojekyll` and `.well-known/assetlinks.json` go up too (easiest from a computer, because phones often hide files starting with a dot).
4. In the repo go to **Settings > Pages**, set the source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
5. After a minute or two it's live at `https://YOURUSERNAME.github.io/`. Open it in Chrome on your phone and play a game to check it.

If you already used your `.github.io` repo for the earlier version, just replace the files with these, and delete the old `server` folder if you uploaded it.

## Step 2: Test at a real board

- **Voice:** tap **Say darts** and say "treble twenty, five, double sixteen", or a total like "a hundred". Chrome asks for the microphone the first time.
- **Camera (beta):** prop the phone on a stand, tap **Camera scoring (beta)**, and tap the four points it asks for. Chrome asks for the camera the first time.
- If either is blocked on a Samsung, check the **Camera access** and **Microphone access** quick-settings tiles, then **Settings > Apps > Chrome > Permissions**.

## Step 3: Wrap it as an Android app (PWABuilder)

1. Go to **pwabuilder.com** and enter `https://YOURUSERNAME.github.io/`.
2. Click **Package for stores**, choose **Android**, then **Generate package** (Google Play).
3. In the options set:
   - **Package ID**: something unique you keep forever, e.g. `com.yourname.dartscorer`
   - **App name** and **Short name**: your chosen name
   - Leave signing on **New** so PWABuilder makes a signing key.
4. Download the zip. Inside you'll find an **.aab** file (what you upload to Play), a **signing key** plus a text file with its passwords, and an **assetlinks.json**.
5. **Back up the signing key and passwords** in two places. Lose them and you can never update the app.

Camera and microphone work inside the Android app because it runs on Chrome; the phone asks the player for permission the first time each is used.

## Step 4: Link the app to the website

1. Copy PWABuilder's `assetlinks.json` over `.well-known/assetlinks.json` in your GitHub repo.
2. Once the app is in the Play Console (step 5), go to **Test and release > App integrity > App signing**, copy the **SHA-256 certificate fingerprint** of the app signing key, and add it as a second entry in `sha256_cert_fingerprints`.
3. Check it shows at `https://YOURUSERNAME.github.io/.well-known/assetlinks.json`.

If this is wrong, the app still works but shows a browser address bar at the top.

## Step 5: Google Play Console

1. Sign up at **play.google.com/console** as a personal developer, pay the one-off $25 and verify your identity.
2. **Create app**: your app name, type **App**, **Free**.
3. **App content**:
   - **Privacy policy**: `https://YOURUSERNAME.github.io/privacy.html`
   - **Data safety**: no data collected or shared. Camera images are processed on the device only. Voice uses the phone's built-in speech recognition. No accounts, no location, no ads.
   - **Ads**: No.
   - **Content rating**: fill in the questionnaire.
   - **Target audience**: adults (pub use).
4. **Store listing**: short description, full description, the 512px icon (`icons/icon-512.png`), at least two phone screenshots, and a 1024x500 feature graphic.
5. **Closed testing**: new personal accounts need **at least 12 testers opted in for 14 days in a row** before production. Create a closed test, upload the `.aab`, add testers' Google emails and share the opt-in link.
6. After 14 days, apply for **production access** and publish.

## Updating later

- **New features or fixes**: replace the files on GitHub. Everyone gets the update next time they open the app. No new upload to Play needed.
- **Name, icon or package changes**: run PWABuilder again with the **same signing key** and upload the new `.aab`.

## How each feature works

- **Games:** 501, 301, Cricket, Killer, Around the Clock, Shanghai, Halve-It, Bob's 27, High Score.
- **Matches:** first to 1, 2, 3 or 4 legs. The throw alternates each leg.
- **Teams:** pairs share a score and take turns throwing.
- **Voice scoring:** darts ("treble 20, miss, bull"), totals for 501/301 ("ton forty", "26"), and commands ("next", "undo", "bust", "clear"). Hands-free mode keeps listening after each call.
- **Camera (beta):** compares the board before and after each dart and finds the tip. Works best with the phone on a stand, a little to the side, with steady light. Pulling the darts out finishes the visit (can be switched off).
- **History:** finished games and each player's 501/301 average, 180s and best checkout, saved on the phone.
