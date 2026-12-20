# Climbing Injury Atlas: Upper Limb · 攀岩损伤图谱：上肢

An interactive atlas of bouldering and rock climbing injuries of the hand, wrist, elbow and shoulder. Hover over (or tap) a region on the climber to see its differential diagnoses, grouped by tissue type. Select a pathology to see:

- a one-line summary
- the key diagnostic tests
- the physio assessment
- treatment notes
- exercises

Underlined test names open a card that explains how to perform the test and what counts as positive.

## What's in this repo

| Path | Purpose |
|---|---|
| `index.html` | The whole app: page, styles and code in one file |
| `data/ClimbingAtlas.xlsx` | All the content (see the tabs below) |
| `assets/climb2_hd.jpg` | The anatomy photo, sharpened to 4× resolution (1788 × 2988) with Real-ESRGAN |

## The spreadsheet tabs

| Tab | What it holds |
|---|---|
| **Upper Limb** | The pathologies. Required columns: `Region`, `Sub-region`, `Pathology`, `Tissue`, `Key Diagnostic Tests`. Optional: `Treatment Notes`, `Exercises`, `Summary`, `Physio Assessment` |
| **中文** | The Simplified Chinese version, matched to the English rows |
| **Tests** | One row per test card. `Matches` lists the words that become clickable (separate with `;`). `Only for pathologies` limits a card to certain rows. Fill in `Diagnostic accuracy` and `Video URL` whenever you like; they show on the card once filled |
| **Review Notes** | A log of every correction and addition made to your original list, plus items to review |

Put each bullet point on its own line in the cell (Alt+Enter in Excel). A leading `-` is fine.

## Updating the content

Edit `data/ClimbingAtlas.xlsx` and commit it. The live site reads the spreadsheet every time it loads, so your change shows up after GitHub Pages redeploys (usually 1–2 minutes).

`index.html` also holds a built-in copy of the data. The app uses that copy only when it can't read the spreadsheet, for example when you double-click `index.html` on your own computer. To test your edits locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Language

Use the **EN | 中文** switch in the top bar; the app remembers the last choice. To share a link that always opens in Chinese, add `?lang=zh` to the address.

The Chinese text lives on the **中文** tab of the spreadsheet. Each row is matched to the English tab by its grey `Sub-region` and `Pathology` cells, so keep those identical. If you add an English row without a Chinese one, the Chinese view shows that row in English. The Tests tab has Chinese columns too (`测试名称`, `中文匹配词`, `操作方法`, `阳性表现`).

## Moving or adding hotspots

In `index.html`, find the `HOTSPOTS` list under **1. CONFIGURATION**. Each entry has:

- `x` / `y`: position in a 1341 × 2241 coordinate space, which is 3 × the original photo's pixel position. Any higher-resolution copy of the same photo can replace `climb2_hd.jpg` without moving the dots
- `side`: whether its label sits on the `left` or the `right`
- `subRegions`: must match the spreadsheet's `Sub-region` text exactly

## Disclaimer

For education and clinical reasoning support only. It does not replace a full examination or clinical judgement.
