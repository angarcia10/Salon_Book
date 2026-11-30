# Salon Book

A scheduling and client book for a one-chair salon. Plain HTML + JavaScript,
hosted on GitHub Pages, with Firebase Authentication and Cloud Firestore for data.
No build step.

## Files

- `index.html` — the whole app
- `firebase-config.js` — your Firebase project settings
- `firestore.rules` — security rules to paste into Firebase

## 1. Set up Firebase

1. Go to https://console.firebase.google.com and create a project.
2. In **Project settings → Your apps**, add a **Web app**. Copy the config
   object into `firebase-config.js`.
3. **Authentication → Sign-in method**: turn on **Google**, **Email/Password**,
   or both.
4. **Firestore Database → Create database**, start in **production mode**,
   and pick a location near the salon.
5. **Firestore → Rules**: replace the contents with `firestore.rules` and
   click **Publish**.

## 2. Host on GitHub Pages

1. Create a repository and push these three files to the `main` branch
   (README is optional).
2. **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`.
3. Your site will be at `https://<username>.github.io/<repo>/`.
4. Back in Firebase, **Authentication → Settings → Authorized domains**,
   add `<username>.github.io`. Google sign-in fails until you do this.

## 3. Lock it to the owner (recommended)

The rules already keep each account's data private, but anyone who finds the
URL could create their own empty account. To stop that:

- Sign in once to create the owner account.
- **Authentication → Settings → User actions**: untick **Enable create (sign-up)**.
  (Or, in Firestore rules, replace `request.auth.uid == uid` with
  `request.auth.uid == uid && uid == "OWNER_UID"`, using the UID from the
  Authentication → Users list.)

## How data is stored

```
users/{uid}/records/{id}
  kind: "client"   → name, phone, email, birthday, notes, created
  kind: "appt"     → clientId, service, date (YYYY-MM-DD), start (HH:MM),
                     duration (min), price, status, notes, created
  kind: "settings" → salonName, services[], dayStart, dayEnd   (id = "settings")
```

Firestore's offline cache is on, so the app keeps working without signal and
syncs when the connection returns.

## Local testing

ES modules don't load from `file://`. Run a local server in the folder:

```
python3 -m http.server 8000
```

then open http://localhost:8000 (`localhost` is authorized in Firebase by default).

## Free tier

A single salon stays comfortably inside Firebase's free Spark plan
(50k document reads and 20k writes per day).
