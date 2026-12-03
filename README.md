# Pump dashboard: G J N Translines, Chittoor

Daily register website for a petrol pump: meter readings, sales, card / PhonePe / fleet card / bank collections, credit given and received, expenses, cash handed over, closing cash in hand and the stock account. Owners get a dashboard with cumulative sales, litres, credit and expenses by month and financial year.

Sign-in uses Firebase Authentication (username and password, owner and manager roles). Data is stored in Cloud Firestore and protected by `firestore.rules`.

## Before it works
1. Set up Firebase as described in `SETUP-GUIDE.html`, Parts 1 to 5.
2. Paste your `firebaseConfig` block into `index.html` in place of the `PASTE_...` values.
3. Paste `firestore.rules` into Firebase console → Firestore Database → Rules → Publish.

## Hosting with GitHub Pages
Settings → Pages → Source: Deploy from a branch → Branch: main, folder / (root) → Save.
Site: https://nikhilsiddhu111.github.io/pump-dashboard/
Then add `nikhilsiddhu111.github.io` under Firebase console → Authentication → Settings → Authorized domains.
