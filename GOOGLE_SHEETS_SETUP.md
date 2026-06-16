# Find Your Formula Quiz — Google Sheets Setup

The quiz on `/pages/find-your-formula` can save every submission to a Google Sheet via a free Google Apps Script webhook. Follow these steps once, paste the resulting URL into the theme, and every quiz answer will be appended as a new row.

## 1. Create the spreadsheet

1. Go to https://sheets.google.com and create a new blank spreadsheet.
2. Name it `ETERNALITE — Find Your Formula`.
3. In row 1, add these column headers (exact spelling, in this order):

   | A | B | C | D | E | F | G | H | I | J |
   |---|---|---|---|---|---|---|---|---|---|
   | timestamp | name | age | gender | goal | energy | daily | health | result | user_agent |

## 2. Create the Apps Script

1. In the same spreadsheet, click **Extensions → Apps Script**.
2. Delete any existing code and paste the following:

   ```javascript
   function doPost(e) {
     var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
     var data;

     try {
       data = JSON.parse(e.postData.contents);
     } catch (err) {
       return ContentService
         .createTextOutput(JSON.stringify({ ok: false, error: 'Invalid JSON' }))
         .setMimeType(ContentService.MimeType.JSON);
     }

     sheet.appendRow([
       data.timestamp || new Date().toISOString(),
       data.name || '',
       data.age || '',
       data.gender || '',
       data.goal || '',
       data.energy || '',
       data.daily || '',
       data.health || '',
       data.result || '',
       (e && e.parameter && e.parameter.ua) || ''
     ]);

     return ContentService
       .createTextOutput(JSON.stringify({ ok: true }))
       .setMimeType(ContentService.MimeType.JSON);
   }

   function doGet() {
     return ContentService
       .createTextOutput('ETERNALITE quiz webhook is live.')
       .setMimeType(ContentService.MimeType.TEXT);
   }
   ```

3. Click **Save** (disk icon). Name the project `ETERNALITE Quiz Webhook`.

## 3. Deploy as a web app

1. Click **Deploy → New deployment**.
2. Gear icon → select type **Web app**.
3. Configure:
   - **Description**: `Quiz webhook v1`
   - **Execute as**: `Me (your@email.com)`
   - **Who has access**: `Anyone` (required — Shopify storefront calls this anonymously)
4. Click **Deploy**.
5. First time only: click **Authorize access** → choose your Google account → **Advanced** → **Go to ETERNALITE Quiz Webhook (unsafe)** → **Allow**. (The "unsafe" warning is standard for unverified scripts you deploy yourself.)
6. Copy the **Web app URL**. It looks like:
   `https://script.google.com/macros/s/AKfycbw.../exec`

## 4. Paste into the theme

1. In Shopify admin: **Online Store → Themes → Customize** on the live theme.
2. Navigate to the Find Your Formula page.
3. Select the **EL Quiz** section.
4. Paste the web app URL into **Google Apps Script Webhook URL**.
5. Save.

That's it. The next quiz submission will write a new row to the sheet.

## 5. Testing

- Open `/pages/find-your-formula` in an incognito window.
- Complete the quiz.
- Refresh the Google Sheet — a new row should appear within a few seconds.

If nothing appears:

- Open the browser devtools Console. The quiz logs `[Quiz] No webhook configured. Answers: ...` when the setting is blank, or `Save error: ...` if the fetch fails.
- Confirm the deployment access is `Anyone` (not `Anyone with a Google account`).
- Confirm the URL ends in `/exec`, not `/dev`.
- The quiz uses `mode: 'no-cors'`, so the browser will not surface error status codes — check the Apps Script execution log under **Executions** in the Apps Script editor.

## 6. Redeploying after code changes

If you edit the Apps Script:

1. **Deploy → Manage deployments → pencil icon → Version: New version → Deploy.**
2. The URL stays the same — no theme change needed.

## Privacy note

The quiz collects first name, age, optional gender, and four preference answers. Make sure your privacy policy discloses this collection and purpose, and that the Google Sheet is only accessible to staff who need it.
