# Setting up Our plans (free)

This takes about 15 minutes on a computer. You only do it once.

You'll use two free services:

- **Firebase** (by Google) stores your plans and handles signing in, so you both see the same plans on every device.
- **GitHub Pages** puts the website online at an address you can open on your phones.

Neither needs a credit card.

---

## Part 1: Firebase (stores your plans)

### 1. Create a project

1. Go to https://console.firebase.google.com and sign in with your Google account.
2. Click **Create a project** (or **Add project**).
3. Name it something like `our-plans` and continue.
4. When it asks about Google Analytics, you can turn it off. Click **Create project**.

### 2. Get your settings and put them in config.js

1. On your project's home page, click the **Web** icon (it looks like `</>`).
2. Give it a nickname like `our-plans-web`. Leave "Firebase Hosting" unticked. Click **Register app**.
3. Firebase shows some code containing `const firebaseConfig = { ... }`.
4. Open `config.js` from this folder in any text editor (Notepad, TextEdit, VS Code).
5. Replace the placeholder values (`apiKey`, `authDomain`, `projectId` and so on) with the ones Firebase shows you. Keep the quotes and commas. Save the file.

If you close that screen by accident, you can find it again under the gear icon, then **Project settings**, then scroll to **Your apps**.

### 3. Turn on sign-in and create your two accounts

1. In the left menu, open **Build**, then **Authentication**, then click **Get started**.
2. On the **Sign-in method** tab, click **Email/Password**, switch on the first toggle, and click **Save**.
3. Go to the **Users** tab and click **Add user**. Enter your email and a password.
4. Click **Add user** again and add your girlfriend's email and a password for her. She can change it later with "Forgot password?" on the sign-in screen.

### 4. Create the database

1. In the left menu, open **Build**, then **Firestore Database**, then click **Create database**.
2. If it asks for an edition, choose **Standard**.
3. For location, pick one close to you (for India, `asia-south1 (Mumbai)`). This can't be changed later.
4. Choose **Start in production mode** and click **Create**.

### 5. Let only the two of you in

1. Still in Firestore Database, open the **Rules** tab.
2. Delete everything there and paste this in:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isUs() {
      return request.auth != null
        && request.auth.token.email in ['your.email@gmail.com', 'her.email@gmail.com'];
    }
    match /plans/{planId} {
      allow read, write: if isUs();
    }
    match /settings/{docId} {
      allow read, write: if isUs();
    }
  }
}
```

3. Replace the two example emails with the exact emails you used in step 3, in lowercase.
4. Click **Publish**.

These rules live only inside Firebase, so your emails don't end up on the public website.

---

## Part 2: GitHub Pages (puts the site online)

### 6. Upload the files

1. Go to https://github.com and create a free account if you don't have one.
2. Click the **+** at the top right, then **New repository**.
3. Name it `our-plans`, choose **Public**, and click **Create repository**.
4. On the next page, click the link that says **uploading an existing file**.
5. Drag in these files from this folder: `index.html`, `config.js` (the one you edited), `sw.js`, `manifest.webmanifest`, `favicon.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`. You don't need to upload `SETUP.md`.
6. Click **Commit changes**.

### 7. Turn on the website

1. In your repository, click **Settings**, then **Pages** in the left menu.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
4. Wait a minute or two and refresh. Your address appears at the top, like `https://your-username.github.io/our-plans/`.

Open it, sign in, and add your first plan.

---

## Part 3: Put it on your phones

Send the address to your girlfriend, then on each phone:

- **iPhone:** open the link in **Safari**, tap the **Share** button, then **Add to Home Screen**.
- **Android:** open the link in **Chrome**, tap the menu (**⋮**), then **Add to Home screen** or **Install app**.

It gets its own icon and opens full screen like an app. Sign in once on each phone and it remembers you. Plans you add show up on the other phone within a second or two, and the app still opens without internet (changes sync when you're back online).

---

## Good to know

**Is it private?** The website's code is public on GitHub, but your plans aren't. They're stored in Firebase and only the two emails in your rules can read or change them. The values in `config.js` are designed to be public, so that's fine. Never put a password in any of the files.

**Is it really free?** Yes. Firebase's free plan allows tens of thousands of reads and writes per day, far more than two people will ever use, and GitHub Pages is free for public repositories.

**Changing something later:** in your GitHub repository, click **Add file**, then **Upload files**, and drag in the new version. It replaces the old one. Phones pick up the change the next time they open the app with internet.

**Adding another person later:** add them in Firebase under Authentication, then Users, and add their email to the list in your Firestore rules.

---

## If something isn't working

- **The page says "Almost there":** `config.js` still has the placeholder values, or the edited file wasn't uploaded.
- **"That email and password don't match":** check the user exists under Authentication, then Users, or use "Forgot password?".
- **"This account doesn't have access":** the email in your Firestore rules doesn't exactly match the account's email. Check spelling and use lowercase, then click Publish again.
- **The phone shows an old version:** close the app fully and reopen it while connected to the internet.
- **GitHub address shows a 404:** wait a couple more minutes after turning on Pages, and check that `index.html` is in the main folder of the repository, not inside a subfolder.
