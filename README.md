# ReturnWise

**Intelligent Returns & Warranty Resolution Platform**

ReturnWise is a hackathon web app for following a retail claim from purchase lookup to final decision. A retailer can see why a purchase qualifies, who needs to act next, and what evidence informed the outcome.

## Run locally

Keep all six repository files together. Double-click `index.html` to open the app in Chrome or Edge. To edit it, open the extracted folder in VS Code.

If you have Python installed, you can also run a local server from the VS Code PowerShell terminal:

```powershell
py -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). Use the same browser and address throughout a demo so each role sees the same records.

## Try a claim

On first use, the app creates 48 sample purchases and 40 sample claims. Purchase **PO-7342** is a backpack bought 30 days before the demo data was created. Its seven-day return window has closed, but its 180-day warranty is still active at the start of the demo.

| Demo role | Action |
| --- | --- |
| Customer | Open **Check eligibility**, select **PO-7342**, then **Start claim for this purchase**. Select **Warranty**, describe the broken zipper, optionally attach a photo, and submit. |
| Retailer | Open the new claim from **Latest claims** and select **Send for inspection**. |
| Service center | Reopen the claim, describe the inspection finding, and select **Complete inspection**. |
| Warranty admin | Review the finding, add a reason, and approve or reject the warranty claim. The retailer handles the final decision on returns. |

Close the claim dialog before switching roles. After the decision, open **Audit log** to follow the handoffs, or look up the same purchase to see its existing claim ID.

## How decisions work

- **Policy evaluation.** The app compares the purchase age at filing with the category-specific return or warranty window. The last day of each window counts. Eligibility and final approval are separate decisions.
- **Duplicate prevention.** Each sample purchase represents one unit. A second claim against that unit is blocked, including after the first claim closes.
- **Evidence and history.** A claim can hold JPG, PNG, WebP, or PDF evidence up to 2 MB per file. Its history records the demo role, time, and action.
- **Deadline tracking.** Each claim has a three-day resolution target. The deadline queue surfaces overdue cases and cases due within 24 hours.

## Implementation

| File | Purpose |
| --- | --- |
| `index.html` | Website entry point |
| `app.js` | Sample records, policy rules, claim workflow, evidence, and IndexedDB storage |
| `desk.js` | Dispatch dashboard, eligibility lookup, and deadline queue |
| `style.css` | Base layout, forms, tables, and dialogs |
| `desk.css` | Dispatch theme and responsive styling |

All decision rules run in JavaScript. IndexedDB keeps claims and evidence in the current browser profile. The role switcher simulates the four participants on one device. A shared deployment for real retail staff would require authentication, server-side access controls, and shared storage.

## Publish with GitHub Pages

1. Upload the six extracted files directly to the root of your repository and commit them to `main`.
2. In **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/ (root)**, then save.
3. Once deployment finishes, open **Visit site** on the Pages settings screen. Each visitor starts with their own browser-local demo data.
