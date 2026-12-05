# Receipt Ingester

A small Mac app that turns AirDropped receipt photos into rows in a Numbers spreadsheet.

Open the app, AirDrop receipt photos from your iPhone to your Mac, and each one is read automatically and added to your spreadsheet:

| Business | Cost | Payment Date | Notes | Payment (Chq#) |
|---|---|---|---|---|
| Home Depot | $42.18 | 11/23/26 | Lumber, deck screws, wood stain | 4417 |

A notification confirms every receipt, with your running totals:

> ✅ Home Depot · $42.18 · Card 4417
> This month: $412.60 · Total: $4,870.15

The original photo is filed in a **Receipts** folder next to your spreadsheet, sorted by year and month.

---

## Install (one time, about 5 minutes)

1. **Download** [**Receipt-Ingester.zip**](../../releases/latest) from the latest release (click the file name under *Assets*).
2. **Double-click** the zip in your Downloads folder. Drag **Receipt Ingester** into your **Applications** folder.
3. **Open it the first time.** Double-click **Receipt Ingester** in Applications. macOS will say it can't verify the app. That's expected for small personal apps. Click **Done**, then:
   - Open **System Settings → Privacy & Security**.
   - Scroll down and click **Open Anyway** next to "Receipt Ingester", then enter your Mac password.
4. **Paste the Claude API key** when asked. It's saved in your Mac's Keychain.
5. **Choose your spreadsheet** (for example, *Outgoing_Expenses* in iCloud Drive).
6. **Allow the permission prompts.** Each one appears once:
   - Access to the **Downloads** folder (and iCloud Drive, if asked)
   - Permission to control **Numbers**
   - **Notifications**

## Everyday use

1. **Open Receipt Ingester.** Its window shows which spreadsheet receipts go into. Click **Choose Spreadsheet…** to switch files, then click **Start**. A notification says it's on.
2. **AirDrop your receipt photos** from your iPhone to the Mac. You can send several at once.
3. **Watch for the notifications.** Each receipt takes a few seconds.
4. **When you're done,** click the Receipt Ingester icon in the Dock to bring its window back, then click **Quit** (or press ⌘Q). The icon disappears from the Dock when it's off.

The app only looks at photos that arrive *while it's open*. Old pictures in Downloads are never touched.

### Tips for good results

- **One receipt per photo**, flat and well lit, with the total and date visible.
- If a notification says **"needs a look"**, the photo was moved to **Receipts › Needs Review**. Either type the row in yourself, or retake the photo and AirDrop it again. To retry the same photo, drag it from *Needs Review* back into **Downloads** while the app is open.
- If a receipt doesn't show which card was used, the card column is left blank for you to fill in.
- Receipts already in the spreadsheet (same business, amount and date) aren't added twice.

### Please don't

- **Rename or move the spreadsheet**, or rename its column headings. (If you do, click **Choose Spreadsheet…** in the app's window and pick it again.)
- **Turn off "Keep Downloaded"** for the spreadsheet. In Finder, right-click it and make sure **Keep Downloaded** is checked.

### The app's window

The window has three buttons: **Quit**, **Choose Spreadsheet…** and **Start** (shown as **Keep Running** while it's on). While the app is on, click its Dock icon to bring the window back.

New receipts are always added **below the last row that has anything in it**. Existing rows are never changed.

---

## Troubleshooting

| Message | What to do |
|---|---|
| "Claude rejected the API key" | The app asks for a new key right away. Paste a fresh one from the Claude Console. |
| "Your credit balance is too low" or "spend limit" | Add credit or raise the limit in the Claude Console (Billing / Limits). |
| "Couldn't reach Claude" | Check the internet connection, then drag the photo from *Needs Review* back into Downloads. |
| "Couldn't find a table with Business and Cost columns" | The spreadsheet's headings were changed. Rename them back, or click **Choose Spreadsheet…** and pick the right file. |
| Nothing happens after AirDrop | Make sure the app is open (it's in the Dock), and check System Settings → Privacy & Security → Files and Folders that Downloads access is allowed. |

---

## For the maintainer

**How it works.** `src/ReceiptIngester.applescript` is a stay-open applet (the Numbers part, `src/AddToNumbers.applescript`, is compiled on first use because it needs Numbers installed) that checks `~/Downloads` every 3 seconds for new images (JPG, PNG, HEIC). `src/ingest.sh` converts each photo to a JPEG at most 1568 px wide with `sips`, sends it to the Claude Messages API with a forced `record_receipt` tool call, validates the fields, and returns them. The applet then writes the row through Numbers' AppleScript support, so iCloud syncing behaves exactly as if it were typed by hand. Everything uses tools built into macOS. Nothing needs to be installed.

**Column mapping.** Columns are found by heading text, so their order doesn't matter: *Business*, *Cost*, a heading containing *Date*, *Notes*, and a heading containing *Chq*, *Card* or *Payment (*. New rows go directly below the last row with content in any column (a fully empty row there is used; otherwise a row is added above any footer rows), so existing rows are never written to. Rows whose Business contains "total" are left out of the running totals.

**Settings and secrets.** The API key lives in the login Keychain (service "Receipt Ingester API Key"). The app asks again automatically if Claude rejects it; to replace it by hand, run `security delete-generic-password -s "Receipt Ingester API Key"` and reopen the app. The spreadsheet path is in `defaults read com.receipt-ingester`. No personal data is stored in this repo.

**Model and cost.** The default model is Claude Haiku 5.5, about $0.0004 per receipt (well under $1 a month at 200 receipts). For tougher receipts, switch to Sonnet:

```sh
defaults write com.receipt-ingester Model claude-sonnet-5-5
```

Go back with `defaults delete com.receipt-ingester Model`. Use a dedicated Console workspace with a monthly spend limit for this key.

**Building and releasing.** GitHub Actions builds on macOS for every push and runs the tests. To publish a new download, go to **Releases → Draft a new release**, create a tag such as `v1.0.1`, and click **Publish release**. About a minute later `Receipt-Ingester.zip` is attached to it, and the install link above always points to the latest one. After updating, macOS asks for the permissions again once, because each build gets a new ad-hoc signature.

**Tests.** `bash tests/test_ingest.sh` runs the helper against stand-ins for the macOS tools and the API (needs `python3`).
