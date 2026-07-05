# Projects Index

Source: `project-2.xlsx` (16 rows) + 2 folder-only projects (Marriott Marquis, ITC Grand Chola).
_Last refreshed: 2026-07-05 — reflects the WhatsApp photo drops and the website wiring._

The website (`velmont-website/data/projects.json`) now carries **19 projects**, ordered on the
`/work` grid by **image strength**: strongest galleries first, thin (1–2 image) projects next,
zero-image placeholders last. See `_images-needed.md` for the client request list.

## Tier 1 — Strong galleries, ordered by photo count (10)

| # | Website slug | Folder | Category | Images |
|---:|---|---|---|---:|
| 1 | itc-ratnadipa-colombo | Itc colombo - sri lanka | Hotel | 8 ✅ |
| 2 | taj-malabar-kochi | Taj - Kochi | Hotel (heritage) | 7 ✅ |
| 3 | marriott-marquis-delhi | Marriot - marquis - Delhi | Hotel | 7 ✅ |
| 4 | taj-exotica-andaman | Taj andaman and nicobar | Resort | 7 ✅ |
| 5 | jw-marriott-bengaluru | Jw marriot - bangalore nandi hills | Hotel | 5 ✅ |
| 6 | shell-nctb-bangalore | Shell NCTB - Bangalore | Office / R&D | 4 ✅ |
| 7 | itc-grand-chola-chennai | ITC Grand Chola-Hotel Chennai- year 2013 | Hotel | 4 ✅ **new — not in Excel** |
| 8 | allianz-trivandrum | Allianz - Trivandrum | Office | 3 ✅ |
| 9 | wells-fargo-chennai | Wells fargo - Chennai | Office | 3 ✅ |
| 10 | kauvery-hospital-chennai | Kauvery hospital - Chennai | Hospital | 3 ✅ |

## Tier 2 — Thin (1–2 images, real but weak) (3)

| # | Website slug | Folder | Category | Images |
|---:|---|---|---|---:|
| 11 | shibaura-machine-chennai | Shibaura machine - Chennai | Industrial | 2 ⚠️ both exterior, no interior |
| 12 | mea-bangalore | Ministry of external affairs (MEA) | Office (Govt) | 1 ⚠️ |
| 13 | moxy-bangalore-airport | Moxy - Bangalore airport | Hotel | 1 ⚠️ |

## Tier 3 — Zero images, placeholder (6)

| # | Website slug | Folder | Category | Images |
|---:|---|---|---|---:|
| 14 | apollo-hospital-gurugram | Apollo hospital - Gurugram | Hospital | 0 ⏳ |
| 15 | embassy-chennai | Embassy - Chennai | Office | 0 ⏳ |
| 16 | gopalan-mall-bangalore | Gopalan mall - Bangalore | Mall | 0 ⏳ |
| 17 | ireo-grand-hyatt-gurugram | Ireo grand hyatt - Gurugram | Hotel | 0 ⏳ |
| 18 | shangri-la-bangalore | Shangri-la - Bangalore | Hotel | 0 ⏳ |
| 19 | taj-cial-kochi | _(no folder yet)_ | Hotel (airport) | 0 ⏳ |

## Notes & corrections

- **Two folder-only projects** are not in the Excel master: **Marriott Marquis Delhi** (live) and
  **ITC Grand Chola Chennai 2013** (newly added). Ask the client to add ITC Grand Chola to the sheet.
- **Taj Malabar ≠ Taj CIAL.** The `Taj - Kochi/` folder holds **Taj Malabar** (Willingdon Island,
  heritage) images — now live as `taj-malabar-kochi`. **Taj CIAL** (Nedumbassery airport hotel, Excel
  SL #7) is a *separate* project still on placeholders and needs its own airport-hotel photos.
- **Gopalan Mall** — an earlier auto-fetch reportedly produced 6 images; the folder now has none.
  Treat as needing images.
- Each project folder has an `info.md`; the ⏳ folders also have `_image-sources.md` with source URLs.
