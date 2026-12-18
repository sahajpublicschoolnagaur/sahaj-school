# Sahaj Public School app: free cloud setup

This version of the app runs on its own. It does not need Claude or any subscription.

- **The app itself** is hosted free on Cloudflare Pages.
- **Your data** is stored free in Google Firebase, in the Mumbai region. Firebase's free plan needs no credit card. It allows 1 GB of data and 50,000 reads a day, which is plenty for one school.
- **Admins** sign in with their email and a password. Only the owner, and admins the owner adds, can see anything.

The setup takes about 30 minutes, once.

---

## Part 1. Create the database (Google Firebase)

1. Go to **console.firebase.google.com** and sign in with the school's Google account.
2. Click **Create a project** and name it `sahaj-school`. Turn **Google Analytics off**, then click **Create project**.
3. In the left menu, open **Build → Firestore Database** and click **Create database**.
   - Location: **asia-south1 (Mumbai)**
   - Choose **Start in production mode**, then click **Create**.
4. Open the **Rules** tab of Firestore. Delete everything there and paste in the contents of the file `firestore.rules`.
   - Replace `OWNER_EMAIL` with the owner's email, in small letters. Keep the quotes around it.
   - Click **Publish**.
5. In the left menu, open **Build → Authentication** and click **Get started**. Choose **Email/Password**, switch on the first toggle, then click **Save**.
6. Click the gear icon next to **Project Overview** and choose **Project settings**. Scroll to **Your apps** and click the **</>** (Web) icon.
   - Nickname: `Sahaj app`. Leave Firebase Hosting unticked and click **Register app**.
   - You'll see a block called `firebaseConfig` with `apiKey`, `authDomain` and other values. Copy it. These values are not secret.

## Part 2. Put your details in the app

Open `config.js` in Notepad and fill in two things:
- Next to `owner:`, the owner's email, the same one you used in the rules.
- The six `firebaseConfig` values you copied.

Or send them to Claude, and Claude will fill them in for you.

## Part 3. Put the app online (Cloudflare Pages)

1. Go to **dash.cloudflare.com** and create a free account.
2. Open **Workers & Pages**, click **Create**, then **Pages**, then **Upload assets**.
3. Project name: `sahaj-school`. Drag in the app folder, or the zip file, and click **Deploy**.
4. Your app is now live at an address like **https://sahaj-school.pages.dev**.
5. Back in Firebase, go to **Authentication → Settings → Authorized domains** and add `sahaj-school.pages.dev`.

When the app changes in future, repeat step 3 with the new folder. Your data is not affected.

## Part 4. First sign-in (owner)

1. Open the app address.
2. Tap **First time? Create your password**. Enter the owner email and choose a password.
3. Open the confirmation email (check spam too) and click the link.
4. Come back to the app and tap **I have clicked the link**.

## Part 5. Move your data from the Claude version

1. In the Claude version, go to **Settings → Download full backup**.
2. In the new app, go to **Settings → Restore a backup** and choose that file.

## Part 6. Add other admins

1. In the new app, go to **Settings → Your account**, type the admin's email, and tap **Add admin**.
2. The admin opens the app, taps **First time? Create your password**, and confirms their email.

To remove someone, tap **Remove** next to their email.

## Install on phones (no app store)

- **iPhone:** open the app address in **Safari**, tap **Share**, then **Add to Home Screen**.
- **Android:** open it in **Chrome**, tap the **⋮** menu, then **Install app** (or **Add to Home screen**).
- **Windows PC:** open it in Chrome or Edge and click the install icon in the address bar.

## Good habits

- Download a full backup from Settings once a month and keep it on Google Drive.
- Sending WhatsApp messages works the same as before: tap the green button, then Send in WhatsApp.
