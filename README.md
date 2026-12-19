# 🥙 Don Kebab Tracker

A phone-friendly web app that replaces the Excel business tracker: daily sales, Uber Eats orders,
stock purchases, monthly summary, profit and break-even, stock counts and month-to-month history.
All formulas from the spreadsheet were ported, and checked against it (151 values, 0 differences).

No server, no build step, no dependencies. It is plain HTML, CSS and JavaScript.

## Put it on GitHub and use it from your phone

1. On github.com click **New repository**, name it (for example `don-kebab-tracker`), then **Create repository**.
2. Click **uploading an existing file**, drag in **everything from this folder** (keep the `css`, `js` and `data`
   folders), and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch `main`,
   folder `/ (root)`, and **Save**.
4. After a minute your app is live at `https://YOUR-USER.github.io/don-kebab-tracker/`.
5. On your phone open that link and use **Add to Home Screen** to install it like an app.

You can also just double-click `index.html` to use it on a computer, no internet needed.

## How your data is stored

Data is saved **in the browser of the device you use** (localStorage). It is not uploaded anywhere, so
the GitHub page only holds the app, never your sales.

- Phone and computer do **not** share data automatically.
- Use **Setup → Export backup** to save a `.json` file, and **Import backup** to load it on another device.
- Clearing your browser data erases the app data, so export a backup from time to time.

## Using it

| Tab | What it does |
|---|---|
| **Day** | Pick a day (1–31). Enter quantities sold, discounts, tips, Uber order totals and stock bought. |
| **Summary** | Month totals per item, Uber totals, sales per week. |
| **Profit** | Revenue, stock cost, net profit, food cost check, break-even, daily target, profit per item. |
| **Stock** | Purchases by item and week, month-end stock count, actual stock used. |
| **History** | Month-to-month record and the weekly stock history. |
| **Setup** | Prices (old/new and switch day), purchase prices, recipes, Uber rates, expenses, backup. |

End of month: **History → Save live month here**, then **Setup → Start a new month**
(closing stock becomes next month's opening stock; prices and expenses stay).

Numbers can be typed with a comma or a dot as decimal (`2,5` or `2.5`). Do not type thousand separators.

## Starting values

Prices, recipes, expenses and the weekly stock history come from your Excel file
(`js/defaults.js`, also as `data/defaults.json`). Change them in the app under **Setup**;
no need to edit the code.

## Files

```
index.html            the page
css/style.css         look and layout
js/defaults.js        starting data from your spreadsheet
js/calc.js            all the formulas (profit, break-even, stock used, ...)
js/app.js             screens and saving
manifest.webmanifest  lets phones install it as an app
sw.js, icon.svg       offline support and app icon
```
