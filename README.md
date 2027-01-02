# NSBC Communion Delivery dashboard

Mobile-first dashboard for New Salem Baptist Church's monthly communion delivery. Deacons open one link, see the month's visits grouped by team, and get tap-to-call and tap-to-navigate for every stop.

Live site: https://obsidianjuggernaut.github.io/

## How a deacon posts the monthly list

1. Open the site and tap "Post a new month".
2. Upload the Excel spreadsheet from the church office.
3. Check the summary (service date, member count, month) and enter the ministry code.
4. Tap "Post the list & get the link", then Copy / Text / Email the link. The link is different every month, so send the new one each time.

No JSON, no git, no file naming. The month is read from the spreadsheet itself.

## How it works

- **This repo is the site.** GitHub Pages serves `index.html` and the published lists in `lists/` (one `<mmmyyyy>.json` per month, plus `manifest.json` naming every published month).
- **Publishing** goes through a Cloudflare Worker. The page encrypts the parsed list in the browser and POSTs it with the ministry code; the Worker verifies the code, commits the encrypted `lists/<id>.json` and the updated manifest with a repo-scoped token, and returns the address `?list=<id>`. The page then adds the key, so the link to share is `?list=<id>#k=<key>`. The Worker never receives the key.
- **Loading**: `?list=<id>#k=<key>` opens that month. Without the key, or at the bare site address, the page shows a notice that the list is protected. Posting a month again makes a new key, and the earlier link for that month stops working. Old `#data=` links still render.
- **Privacy**: each list is stored scrambled (AES-256-GCM) with its own random key. The key travels only in the link, after `#k=`, and browsers do not send that part to GitHub. Anyone with a month's link can read that month, so send it only to the ministry. Never commit a readable list: the scrambled text sits in `onDeck` because the publish Worker keeps only known fields.

## Monthly data format

This is the readable form, before encryption. Never commit a real list in this form; `lists/example.json` is made-up data.

```json
{
  "members": [{ "firstName": "", "lastName": "", "fullAddress": "", "phone": "",
                "pocFirst": "", "pocLast": "", "pocPhone": "", "pocEmail": "",
                "deaconTeam": "", "notes": "" }],
  "svcDate": "Sunday, July 5, 2026",
  "onDeck": [], "unavail": []
}
```

## Spreadsheet expectations

Row 1-4: church name, address, service date (weekday name triggers detection). Header row contains "First Name"; columns are matched by name (Address, City, State, Zip, Phone, Point of Contact fields, Deacon(s) Team Assigned, Notes). A "Deacon Teams on Deck" section at the bottom, with an "Unavailable" subsection, is parsed into chips.

## Backup publish path (if the Worker is down)

The `update-communion` skill on Sedric's Mac encrypts a month JSON, writes only the encrypted file into `lists/`, updates the manifest, commits, and pushes. Same result, no Worker involved.

## History

The dashboard previously lived at `/nsbc-communion-delivery/`; that address no longer works. The v1 flow (Save JSON, manual git push, `#data=` long links) was retired 2026-07-17.
