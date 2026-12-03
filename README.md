# Pump dashboard: G J N Translines, Chittoor

Daily register website for a petrol pump: meter readings, sales, card / PhonePe / fleet card / bank collections, credit given and received, expenses, cash handed over, closing cash in hand and the stock account, with an owner dashboard of cumulative sales, litres, credit and expenses.

There is no login: anyone with the website address can open it, and read or change the data.

## Setup
1. Firebase console → Project settings → Your apps → Config: copy the `firebaseConfig` block into `index.html` in place of the `PASTE_...` values.
2. Firebase console → Firestore Database → Rules: paste the contents of `firestore.rules` → Publish.
3. Upload `index.html` to this repository; Vercel publishes it automatically.
