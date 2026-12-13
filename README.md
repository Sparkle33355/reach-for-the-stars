# Reach for the Stars — iPhone App

This folder is everything needed to turn the "Reach for the Stars" game
into a real iPhone app. The game file itself is already inside this
folder (in the `www` folder), so you do not need to send it again.

## What is in here

- `www/index.html` — the game. Do not change this file.
- `assets/` — the app icon (gold star) and the splash screen.
- `codemagic.yaml` — instructions for the cloud computer that builds the app.
- `package.json` and `package-lock.json` — a list of the tools the project needs.
- `capacitor.config.ts` — the app's name and settings.

There is no `ios` folder in here on purpose. The cloud computer makes
it fresh every time it builds, so there is nothing big to upload.

## Step 1: Put these files on GitHub

Your repo is already made: `reach-for-the-stars` under Sparkle33355.
Do this on github.com in your browser. Everything here is taps only,
no dragging.

### Round 1 — the loose files

1. Open your repo page.
2. Click the link that says **uploading an existing file**.
3. Click **choose your files**.
4. Go to Downloads, open the `reach-for-the-stars-flat` folder, and
   pick these 5 files: `package.json`, `package-lock.json`,
   `capacitor.config.ts`, `codemagic.yaml`, `README.md`.
5. Click the green **Commit changes** button.

### Round 2 — the game file

1. Back on the repo page, click **Add file**, then **Create new file**.
2. In the filename box at the top, type: `www/placeholder.txt`
3. In the big box, type: `x`
4. Click the green **Commit new file** button.
5. Now tap the `www` folder to open it.
6. Click **Add file**, then **Upload files**.
7. Click **choose your files**. Go to Downloads, open
   `reach-for-the-stars-flat`, open the `www` folder, and pick
   `index.html`.
8. Click the green **Commit changes** button.

(The `placeholder.txt` file just holds the folder open. It does
nothing and can stay there.)

### Round 3 — the icon pictures

1. Back on the repo page, click **Add file**, then **Create new file**.
2. In the filename box at the top, type: `assets/placeholder.txt`
3. In the big box, type: `x`
4. Click the green **Commit new file** button.
5. Now tap the `assets` folder to open it.
6. Click **Add file**, then **Upload files**.
7. Click **choose your files**. Go to Downloads, open
   `reach-for-the-stars-flat`, open the `assets` folder, and pick
   `icon.png` and `splash.png`.
8. Click the green **Commit changes** button.

That is it for GitHub. The address will be:
github.com/Sparkle33355/reach-for-the-stars

## Step 2: Connect it to Codemagic

You already have a Codemagic account. Do this on codemagic.io:

1. Sign in to Codemagic.
2. Click **Add application**.
3. Pick **GitHub** and sign in with GitHub if it asks.
4. Find `reach-for-the-stars` in the list and click it.
5. Codemagic will find the `codemagic.yaml` file by itself. Click
   **Start your first build** (or **Start build**).
6. Wait about 10 to 20 minutes. The build will either say **Succeeded**
   or **Failed**.
   - If it says Succeeded, the app compiled fine. That is all this
     first build is for — it proves the wrapper works.
   - If it says Failed, copy the error or take a screenshot and send
     it to Rio. Do not try to fix it yourself.

## Step 3 (later): The Apple Developer account — $99 a year

You do NOT need this yet. Only do this step when you are ready to put
the game in the App Store for real.

1. Go to developer.apple.com and sign up with your Apple ID. It costs
   $99 a year. Apple will ask for your name and payment. This can take
   a day or two for Apple to approve.
2. Once you have it, go back to Codemagic, open your app's settings,
   and set up **code signing**. Codemagic has a button for this — it
   walks you through it with your Apple ID. You do not need to type
   any long numbers or codes yourself.
3. In this folder, open `codemagic.yaml` and remove the `#` from the
   start of every line in the "SIGNED RELEASE BUILD" section at the
   bottom. Upload the changed file to GitHub the same way as Step 1.
4. Push the change and Codemagic will build a real app file (an .ipa)
   that can go to Apple for review.
5. Apple reviews the app (about a day or two), then it appears in the
   App Store.

## If the game ever changes

If ChatGPT gives you a new version of the game:

1. Save the new file as `index.html`.
2. Open the repository, click the `www` folder, click `index.html`,
   click the pencil icon, and upload the new file.
3. Codemagic will build again automatically.

## If something goes wrong

- GitHub or Codemagic ask for a password or a code: they will send it
  to your email. Do not share passwords with anyone, including Rio.
- A build fails: send Rio a screenshot of the error. Do not delete
  anything.
- Nothing here costs money except the Apple Developer account ($99/year,
  only when you are ready). GitHub and Codemagic are free for this.
