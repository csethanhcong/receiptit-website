# Posts — copy/paste ready
# Site: https://website-mu-one-87.vercel.app
# Don't change the voice. Post as written.

---

## 1. Reddit — r/SideProject  (post now)
reddit.com/r/SideProject/submit → text post

**Title:**
I built a receipt scanner that runs entirely on your iPhone. No server, no account. Here's the weird stuff I ran into.

**Body:**
Frustrated me enough to build it: every receipt app is either $5/month or "free" because it quietly sells your purchase history. Fetch Rewards makes this mandatory in their privacy policy — you can't opt out without deleting your account.

So I gave myself one constraint: no server. Everything has to run on the device.

Ended up using Apple Foundation Models (LanguageModelSession) for the extraction. A few things nobody told me:

The spell correction in Vision will destroy receipt data by default. VNRecognizeTextRequest has `usesLanguageCorrection = true` out of the box. Turned "ORIG AMT" into "ORIG AMP" and "SKU#" into "SKI#" on me. Turn it off immediately.

Cold start on LanguageModelSession is ~800ms. Call `.prewarm()` during view appear and it drops to ~200ms. Not documented anywhere I could find.

iOS 26's `RecognizeDocumentsRequest` understands table structure. This matters for itemized receipts — older text-line approaches give you a flat list of strings and you have to reconstruct the columns yourself. The new API already knows columns exist.

I also added a warranty tracker — scan any product receipt, set an expiry date, get a push notification before it runs out. That ended up being the thing people react most to when they try it.

App Store review in progress. Website: https://website-mu-one-87.vercel.app

Happy to go deeper on any of the Foundation Models stuff if anyone's curious.

---

## 2. Reddit — r/privacy  (a few hours after r/SideProject)
reddit.com/r/privacy/submit → text post

**Title:**
Built an iOS receipt scanner where the privacy guarantee is architectural, not just a policy

**Body:**
Most "privacy-focused" apps still send your data to a server. The privacy lives in their terms, not their code.

Receipt It has no network entitlement. The app cannot make HTTP requests. You can verify this yourself with Little Snitch or Charles Proxy — nothing leaves the device. Not because I'm trustworthy, but because the capability isn't there.

The whole pipeline runs locally: camera → Vision OCR → Apple Foundation Models extraction → SwiftData on-device storage. No step that touches a network.

Compare to Fetch Rewards, which states in their privacy policy that sharing purchase history with brands is a condition of use, not an opt-in. Or Expensify, which keeps receipts on their servers indefinitely.

Free, no account, no server. iOS 26, iPhone 15 Pro or later for the AI extraction.

https://website-mu-one-87.vercel.app

---

## 3. Hacker News — Show HN  (weekday 9am ET, aim for Tue or Wed)
news.ycombinator.com/submit

**Title:**
Show HN: Receipt It – on-device receipt scanner using Apple Foundation Models

**Body:**
Built a receipt scanner for iOS that uses LanguageModelSession (Apple's on-device Foundation Models) for structured extraction — merchant, total, date, category, line items. No server, no network entitlement, free.

Things I learned that weren't obvious from the docs:

`usesLanguageCorrection` on VNRecognizeTextRequest is true by default and mangles receipt abbreviations. "SKU#" → "SKI#", "ORIG AMT" → "ORIG AMP". Turn it off.

LanguageModelSession cold start is ~800ms. Calling `.prewarm()` during view appear gets it to ~200ms. This matters for a scan flow where the user expects instant response.

`RecognizeDocumentsRequest` in iOS 26 does real table parsing — it understands that columns exist and gives you structured regions. The older text-line approach gives you a flat list and you infer structure yourself. The new API is much better for itemized receipts.

For persistence: SwiftData for metadata, FileManager app support directory for JPEG images. Storing images as BLOBs in SwiftData kills performance at scale.

Also built a warranty tracker with UNUserNotificationCenter reminders — scan a product receipt, set the expiry date, get notified before it lapses.

https://website-mu-one-87.vercel.app

---

## 4. Twitter/X thread  (after HN, 11am–3pm)
6 tweets in a thread. Don't combine them.

**Tweet 1 — pin this:**
just shipped a receipt scanner that runs 100% on your iPhone — no account, no server, costs nothing

the thing I kept thinking about while building it: most "free" receipt apps are free because they sell what you buy

how it works and some weird stuff I ran into →

**Tweet 2:**
Fetch Rewards' privacy policy says sharing your purchase history with brands is mandatory, not optional

opt out = delete your account

that bothered me enough to spend a few months building something different. the constraint I gave myself: no server. at all.

**Tweet 3:**
ended up using Apple Foundation Models (LanguageModelSession) to extract fields from receipt photos on-device

merchant, total, date, tax, line items — parsed locally in under 3 seconds

a few things nobody told me:

**Tweet 4:**
VNRecognizeTextRequest has spell correction on by default

it turned "SKU#" into "SKI#" for me

`usesLanguageCorrection = false` fixes it immediately, but it took me longer than I'd like to admit to figure that out

**Tweet 5:**
LanguageModelSession cold start is ~800ms

call `.prewarm()` when the view appears and it drops to ~200ms

also: iOS 26's RecognizeDocumentsRequest understands table structure now — for itemized receipts this is a big deal

**Tweet 6:**
the sleeper feature is the warranty tracker

scan a product receipt → set an expiry date → get a notification before the warranty runs out

it's the thing people respond to most when they try it

free, no account: https://website-mu-one-87.vercel.app

---

## 5. ProductHunt Coming Soon  (do today)
producthunt.com/posts/new

**Name:** Receipt It
**Tagline:** The receipt scanner that can't sell your data — it never touches our servers.

**Description:**
Most receipt apps trade your purchase history for their service. Fetch sells your shopping data to brands by design — it's in their privacy policy. Receipt It can't do that because there's no server to send it to.

Everything runs on your iPhone using Apple Intelligence. Merchants, totals, categories, line items — extracted locally. There's also a warranty tracker: scan a product receipt, set an expiry date, get a push notification before the warranty runs out.

No account. No internet required. Free.

**Link:** https://website-mu-one-87.vercel.app
**Screenshots:** ~/Desktop/receipt-it-screenshots/final-69/ (use all 6)

---

## 6. r/frugal  (later this week)

**Title:**
I stopped losing warranty claims. Built a free iOS app that tracks expiry dates and notifies you before they run out.

**Body:**
Lost a $400 warranty claim on a laptop last year because I forgot when it expired. Had the receipt, just never thought to check the date until it was too late.

Scan any product receipt with Receipt It, set the warranty end date, get a notification before it expires. That's the whole feature.

It's also a full receipt scanner — spending by category, monthly charts, CSV export for taxes.

Free. No subscription. Everything stays on your phone. https://website-mu-one-87.vercel.app

---

## 7. r/personalfinance — comment strategy, not a post

Search recent threads for "receipt tracking app", "expense tracker", "warranty tracking". Only reply when it's genuinely relevant — don't force it.

Example reply when someone asks what app they use for receipts:
"I've been using Receipt It — just launched, free, scans receipts with your camera and pulls out the merchant/total/date automatically on-device. No subscription, nothing uploaded anywhere. Still early but works well: https://website-mu-one-87.vercel.app"
