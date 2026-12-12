# Felix's schedule: standalone app setup

> **Already done for you:** the Firebase settings and both family emails (Melody and Jay) are filled in. Follow the online setup guide from Claude; its step numbers differ from this file.

The app runs in Safari and from an icon on your Home Screen, without Claude. You and Jay share one schedule through a free Google Firebase database, and it opens offline too.

Setup takes about 20–30 minutes, once. You need a Google account (for Firebase) and a free Netlify account (to host the files).

---

## 1. Create the Firebase project

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Create a project**. Name it `felix-schedule`. You can turn Google Analytics off. Click **Create project**.

## 2. Turn on sign-in and add your two accounts

1. In the left menu, open **Build › Authentication** and click **Get started**.
2. Under **Sign-in method**, choose **Email/Password**, switch on the first toggle, and click **Save**.
3. Open the **Users** tab and click **Add user** twice:
   - `miaoli_99@icloud.com` plus a password you choose
   - Jay's email plus a password for him

## 3. Create the database and lock it to your family

1. Open **Build › Firestore Database** and click **Create database**.
2. Choose a location (for example `us-central`) and **Start in production mode**.
3. Open the **Rules** tab. Replace everything with the contents of `firestore.rules` from this folder. First change `JAY_EMAIL_HERE` to Jay's email, in lower case. Click **Publish**.

## 4. Connect the app to Firebase

1. Click the gear icon, then **Project settings**. Under **Your apps**, click the web icon `</>`.
2. Name it `Felix` and click **Register app**. Leave Firebase Hosting unticked.
3. Firebase shows a `firebaseConfig = { … }` block. Open `firebase-config.js` in this folder in any text editor (TextEdit works; use Format › Make Plain Text) and paste those values in place of the `PASTE…` ones.
4. In the same file, change `JAY_EMAIL_HERE` to Jay's email. Save the file.

These values are not passwords. Firebase web keys are meant to be in the app. What keeps your data private is the rule from step 3.

## 5. Put the app online with Netlify

1. Go to https://app.netlify.com/drop and sign up for a free account.
2. Drag this whole folder (the one with `index.html` in it) onto the page. Netlify gives you an address like `https://random-name-123.netlify.app`.
3. Optional: in **Site configuration › Change site name**, rename it, for example `felix-schedule`, to get `https://felix-schedule.netlify.app`.

## 6. Allow that address to sign in

In Firebase, open **Authentication › Settings › Authorized domains**, click **Add domain**, and enter your Netlify address without `https://` (for example `felix-schedule.netlify.app`).

## 7. Install it on both iPhones

1. Open your Netlify address in **Safari**.
2. Sign in with your email and password.
3. The first time only, tap **Load Felix's current schedule**. This loads all the activities, fees and paid status from the Claude version. Only one of you needs to do this.
4. Tap **Share › Add to Home Screen**. From now on, open it from the blue **Felix** calendar icon.

Jay does steps 1, 2 and 4 on his phone with his own email and password.

---

## Everyday use
- Anything one of you changes shows up on the other phone within a second or two.
- Without signal, the app still opens and shows the schedule. Changes made offline sync when the phone is back online.
- **Add to iCloud Calendar** in the Activities tab opens the iPhone share sheet. Choose **Calendar**, or **Save to Files** and then open the file and tap **Add All**.

## Updating the app later
To change the app, edit the files and drag the folder onto your site's **Deploys** page in Netlify. Your data lives in Firebase, so it isn't touched.

## Cost
Firebase's free plan (Spark) and Netlify's free plan are far above what two people use. Neither asks for a credit card at this level.
