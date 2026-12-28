# محفظتي · Mahfazti
 
A personal money manager for iPhone, in Arabic. It keeps all your bank accounts in one place, logs Apple Pay purchases automatically, and asks one question about each: **هذا لإيش؟** (what was this for?)
 
**Live app:** https://kawthar1235.github.io/mahfazti/
 
> تطبيق جوال لإدارة الفلوس: يعرض حساباتك وأرصدتها كبطاقات، ويسجل مشترياتك من Apple Pay ورسائل البنك، ويخصمها من الحساب الصحيح، وأنتِ تختارين التصنيف بضغطة.
 
## Features
 
- **Accounts as wallet cards:** name, bank, type, color, and current balance, with a total across all accounts
- **Automatic logging:** Apple Pay taps and bank SMS messages arrive through iOS Shortcuts
- **Automatic deduction:** each purchase is matched to an account by Wallet card name or by the last 4 digits
- **One-tap categories:** new purchases wait in an inbox, and known merchants get a suggested category
- **No double counting:** a purchase that arrives from both Wallet and SMS is merged into one
- **Transfers** between your own accounts
- **Monthly summary:** spending by category, income, and the previous month's spending
- **Hide balances** with one tap, light and dark themes, right-to-left layout
 
## How it works
 
```
Apple Pay tap ──┐
                ├─> iOS Shortcuts ──POST──> Supabase (log_purchase) ──> Mahfazti
Bank SMS ───────┘                           reads the amount, finds
                                            the account, merges repeats
```
 
The app does not connect to any bank. Each balance is the starting balance you enter, plus and minus the logged transactions.
 
## Tech stack
 
| Part | Built with |
|---|---|
| Front end | HTML, CSS, and vanilla JavaScript in one file, no build step |
| Database and sign-in | Supabase (PostgreSQL, Auth, Row Level Security) |
| Automation | iOS Shortcuts |
| Hosting | GitHub Pages |
 
## Files
 
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `schema.sql` | Tables, security policies, and the `log_purchase` function |
| `icon.png` | Home Screen icon |
 
## Run your own copy
 
Use your own Supabase project. Do not reuse the URL and key in this repository.
 
1. Create a project on [Supabase](https://supabase.com).
2. Open **SQL Editor**, paste all of `schema.sql`, and run it.
3. Fork this repository and set these two lines near the top of `index.html`:
 
   ```js
   const SUPABASE_URL = "https://YOUR-PROJECT.supabase.co";
   const SUPABASE_KEY = "YOUR-PUBLISHABLE-KEY";
   ```
 
   Leave both empty to try the app with sample data.
4. In **Settings > Pages**, deploy from the `main` branch.
5. In Supabase, open **Authentication > URL Configuration** and set **Site URL** to your Pages address.
6. Open the address in Safari, choose **Add to Home Screen**, then create your account from the installed app.
 
## Connect the iPhone
 
In the app, open **الربط** and create a link token. It is shown once, and creating a new one stops the old one.
 
Both automations use the **Get Contents of URL** action:
 
- **URL:** `https://YOUR-PROJECT.supabase.co/rest/v1/rpc/log_purchase`
- **Method:** `POST`
- **Header:** `apikey` with your publishable key
- **Request Body:** JSON, with these text fields:
 
| Automation | Trigger | Fields |
|---|---|---|
| Apple Pay | Wallet: *When I tap a Wallet Card or Pass* | `p_token`, `p_amount`, `p_merchant`, `p_card` |
| Bank SMS | Message: *Message contains* a word your bank always uses | `p_token`, `p_text` |
 
For SMS, add the last 4 digits of each card and account to the matching account in the app.
 
## Privacy and security
 
- Row Level Security limits every user to their own rows.
- The publishable key is meant to be public. **Never** commit a Supabase secret key or a link token.
- Only a hash of the link token is stored in the database.
- The app needs only the last 4 digits, never a full card number.
- Messages containing the trigger word are sent to your own Supabase project. Verification codes and declined payments are ignored and not saved.
 
## Known limits
 
- Apple Pay logging depends on iOS Shortcuts, which can occasionally miss a payment.
- Purchases in a foreign currency are logged without an amount, so you enter the riyal amount yourself.
- SMS wording differs between banks, so some messages may need changes in `schema.sql`.
 
## Author
 
Kawthar Alkhawajah · [@kawthar1235](https://github.com/kawthar1235)
