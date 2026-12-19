# TweetAlert

One social media website with six separately maintained task modules, a shared login, a shared database and one Node.js backend.

## Run it

1. Install [Node.js](https://nodejs.org) **22.13 or newer**.
2. In this folder:
   ```bash
   npm install
   cp .env.example .env      # Windows: copy .env.example .env
   npm start
   ```
3. Open <http://localhost:3000> and create an account.

With the default `.env`, OTP codes are **printed in the terminal** where the server runs. They are still random, expiring and verified by the server. Set up the real services below before showing email or SMS delivery.

Opening `index.html` by double-clicking does not work, and GitHub Pages cannot host this project: it needs the Node.js server.

## Connect the real services

| Feature | Settings in `.env` | Notes |
|---|---|---|
| Email OTP, invoices | `EMAIL_PROVIDER=smtp`, `SMTP_*`, `MAIL_FROM` | Gmail needs an [App Password](https://support.google.com/accounts/answer/185833). |
| SMS OTP | `SMS_PROVIDER=twilio`, `TWILIO_*` | Trial accounts only send to verified numbers. |
| Payments | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Use **test mode** keys from the Razorpay dashboard. |
| Payment webhook (optional, deployed site) | `RAZORPAY_WEBHOOK_SECRET` | URL `/api/subscriptions/webhook`, events `payment.captured`, `order.paid`. |

## Time rules (Asia/Kolkata, enforced by the server)

| Action | Allowed |
|---|---|
| Audio upload (and its OTP) | 2:00 PM up to 7:00 PM |
| Payment | 10:00 AM up to 11:00 AM |
| Mobile login | 10:00 AM up to 1:00 PM |

## Project structure

```
TweetAlert/
├── index.html              Home feed (entry point)
├── login.html  profile.html  settings.html
├── Task_01_Notifications/  index.html, notifications.css, notifications.js
├── Task_02_Audio_Tweets/   index.html, audio.css, audio.js
├── Task_03_Forgot_Password/index.html, password.css, password.js, generator.js
├── Task_04_Subscriptions/  index.html, subscription.css, subscription.js
├── Task_05_Multilanguage/  index.html, language.css, language.js, i18n.js, locales.js
├── Task_06_Login_History/  index.html, login-history.css, login-history.js
├── shared/                 common.css, common.js, api.js, home.js, login.js, profile.js, settings.js
├── backend/                server.js, config/, middleware/, services/, controllers/, routes/
├── test/                   automated tests
└── package.json  README.md  .env.example  .gitignore
```

Backend code per task:

| Task | Controller | Services |
|---|---|---|
| 1 Notifications | `notifications.js` | `events.js` (live updates) |
| 2 Audio | `audio.js` | `audio.js` |
| 3 Password | `password.js` | `otp.js` |
| 4 Subscriptions | `subscriptions.js` | `plans.js`, `razorpay.js`, `invoice.js` |
| 5 Language | `language.js` | `otp.js` |
| 6 Login history | `auth.js`, `loginHistory.js` | `device.js` |

## Notes

- Free plan: 1 tweet per month. Paid plans: the limit counts over the 30 days you paid for. Plans do not renew by themselves.
- Password recovery: once per day per account, by email or mobile.
- The interface is translated into six languages. Emails, SMS texts and the invoice PDF are in English.
- On localhost the saved IP is 127.0.0.1. A public IP shows once the site is online (set TRUST_PROXY=1).
- "Laptop" is a guess from battery information, because a server cannot tell laptop from desktop.

## Put it on GitHub

1. Create an empty repository on <https://github.com/new>.
2. In this folder:
   ```bash
   git init
   git add .
   git commit -m "TweetAlert"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/TweetAlert.git
   git push -u origin main
   ```

`.gitignore` already keeps `.env`, the database and uploads out of the repository. If you upload through the website instead, leave out `.env`, `node_modules`, `data` and `storage`.

## Tests

```bash
npm test
```

The tests replace email, SMS, Razorpay and the clock with test doubles, so they do not prove your live credentials work. Try each service once yourself.
