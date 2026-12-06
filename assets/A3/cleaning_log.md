# Cleaning log

Every manual fix to the extracted rows. Keeps the CSV honest.

Base file: `raw_llm_output/all_v2_gpt-6.csv` (756 rows) → `tashkent_1957_listings.csv` (759 rows).
Fixes below were applied by Claude on 2026-12-06 from the scan check in `prompt_log.md`; the "11 read as И" fix is a pattern confirmed on scan p. 177 and applied everywhere it appears in a tram list. Rows are sorted by page; `id` is the original row id from the GPT-6 file.

| id | page | field | before | after | why |
|----|------|-------|--------|-------|-----|
| 1 | 176 | address | у л. К. М аркса, 33 | ул. К. Маркса, 33 | OCR split letters joined |
| 1 | 176 | transit | 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7 | трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7 | OCR lost '(трамв. 1,'; scan p.176 (screenshot run) has full list |
| 1 | 176 | address_latin | u l. K. M arksa, 33 | ul. K. Marksa, 33 | Latin address re-done after Russian fix |
| 2 | 176 | address | ул. Т. Ш евченко, 33 | ул. Т. Шевченко, 33 | OCR split letters joined |
| 2 | 176 | address_latin | ul. T. Sh evchenko, 33 | ul. T. Shevchenko, 33 | Latin address re-done after Russian fix |
| 9 | 176 | address | Вокзальная плошадь | Вокзальная площадь | OCR щ read as ш; checked against scan p.176 |
| 9 | 176 | address_latin | Vokzalʹnaya ploshadʹ | Vokzalʹnaya ploshchadʹ | Latin address re-done after Russian fix |
| 18 | 177 | transit | (трэдов. 2, 3; тролл. 1, 4, 5; авт. 1, 2, 3, 4, 5, 7) | (трамв. 2, 3; тролл. 1, 4, 5; авт. 1, 2, 3, 4, 5, 7) | OCR garbled трамв. |
| 20 | 177 | transit | (трамв. 8, И; тролл. 1, 4) | (трамв. 8, 11; тролл. 1, 4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 81 | 180 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1, 4; авт. 2, 3) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 2, 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 83 | 180 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1, 4; авт. 1, 2, 3, 4,5,7) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 1, 2, 3, 4,5,7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 84 | 180 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1; авт. 1, 2, 4, 5, 7) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1; авт. 1, 2, 4, 5, 7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 85 | 180 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1; авт. 3) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 91 | 180 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1; авт. 1, 2, 3, 4, 5, 7) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1; авт. 1, 2, 3, 4, 5, 7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 92 | 181 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 99 | 181 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1; авт. 2, 3) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1; авт. 2, 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 101 | 181 | transit | (трамв. 8, 10, И, тролл. 1, 4, авт. 2) | (трамв. 8, 10, 11, тролл. 1, 4, авт. 2) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 104 | 181 | transit | (трамв. 8, 10, И; тролл. 1, 4; авт. 2, 3) | (трамв. 8, 10, 11; тролл. 1, 4; авт. 2, 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 116 | 182 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; авт. 2) | (трамв. 1, 2, 3, 4, 8, 10, 11; авт. 2) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 129 | 183 | transit | (трамв. 1, 4, 8, И; тролл. 1, 2,4) | (трамв. 1, 4, 8, 11; тролл. 1, 2,4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 133 | 183 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1; авт. 1, 2, 3, 4, 5, 7) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1; авт. 1, 2, 3, 4, 5, 7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 163 | 185 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 170 | 185 | name | мастерская артели «К расны й часовщ ик» | мастерская артели «Красный часовщик» | OCR split letters joined |
| 170 | 185 | address | ул. К ирова, 41 | ул. Кирова, 41 | OCR split letters joined |
| 170 | 185 | address_latin | ul. K irova, 41 | ul. Kirova, 41 | Latin address re-done after Russian fix |
| 170 | 185 | name_latin | masterskaya arteli «K rasny y chasovshch ik» | masterskaya arteli «Krasnyy chasovshchik» | Latin name re-done after Russian fix |
| 214 | 136 | transit | (трамв. 1, 4, 8, 10, И; тролл. 1, 4; авт. 2) | (трамв. 1, 4, 8, 10, 11; тролл. 1, 4; авт. 2) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 235 | 138 | transit | (трамв. 1, 4, 8, И; тролл. 1, 2, 4) | (трамв. 1, 4, 8, 11; тролл. 1, 2, 4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 283 | 141 | address | ул. А. Навей, 69 | ул. А. Навои, 69 | OCR error; scan p.141 reads Навои |
| 283 | 141 | address_latin | ul. A. Navey, 69 | ul. A. Navoi, 69 | Latin address re-done after Russian fix |
| 305 | 143 | transit | (трамв. 9, И; тролл. 2; авт. 3) | (трамв. 9, 11; тролл. 2; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 316 | 143 | transit | (трамв. 8, 10, И; тролл. 1, 4) | (трамв. 8, 10, 11; тролл. 1, 4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 328 | 144 | transit | (трамв. 2, 3, 4, 8, 10, И; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | (трамв. 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 329 | 144 | transit | (трамв. 8, 10, И; тролл. 1, 4) | (трамв. 8, 10, 11; тролл. 1, 4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 398 | 148 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1; авт. 2 ) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1; авт. 2 ) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 402 | 149 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; авт. 3) | (трамв. 1, 2, 3, 4, 8, 10, 11; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 404 | 149 | transit | (трамв. 8, 10, И; тролл. 1, 4) | (трамв. 8, 10, 11; тролл. 1, 4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 409 | 149 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 428 | 150 | address | у л. Куйбышева, 15 | ул. Куйбышева, 15 | OCR split letters joined |
| 428 | 150 | address_latin | u l. Kuybysheva, 15 | ul. Kuybysheva, 15 | Latin address re-done after Russian fix |
| 440 | 151 | transit | (трамв. 9, И; тролл. 2; авт. 3) | (трамв. 9, 11; тролл. 2; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 462 | 153 | transit | (трамв. 9, И; тролл. 2; авт. 3) | (трамв. 9, 11; тролл. 2; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 487 | 155 | transit | (трамв. 9, И; тролл. 2; авт. 3) | (трамв. 9, 11; тролл. 2; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 487 | 155 | name | Ремесленное училище № И, электриков | Ремесленное училище № 11, электриков | OCR И for 11 (same pattern as transit) — verify on scan p.155 |
| 495 | 156 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | (трамв. 1, 2, 3, 4, 8, 10, 11; тролл. 1, 4; авт. 1, 2, 3, 4, 5, 7) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 521 | 157 | transit | (трамв. 1, 2, 3, 4, 8, 10, И; авт. 3) | (трамв. 1, 2, 3, 4, 8, 10, 11; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 556 | 159 | transit | (трамв. 8, 10, И; тролл. 1, 4) | (трамв. 8, 10, 11; тролл. 1, 4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 571 | 160 | transit | (трамв. 1, 2, 3, 4, 8, 10, И, тролл. 1, 4; авт. 3) | (трамв. 1, 2, 3, 4, 8, 10, 11, тролл. 1, 4; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 591 | 162 | transit | (трамв. 1, 4, 8, И; тролл 1, 2, 4) | (трамв. 1, 4, 8, 11; тролл 1, 2, 4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 598 | 162 | transit | (трамв. 1, 4, 8, И; тролл. 1, 2, 4) | (трамв. 1, 4, 8, 11; тролл. 1, 2, 4) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 627 | 164 | transit | Гтоамп 9, И; тролл. 2; авт. 3) | (трамв. 9, 11; тролл. 2; авт. 3) | OCR read 11 as И in tram list (scan p.177 confirms pattern) |
| 699 | 171 | address | у л. Чинабадская, у лесопарка «Победа» | ул. Чинабадская, у лесопарка «Победа» | OCR split letters joined |
| 699 | 171 | address_latin | u l. Chinabadskaya, u lesoparka «Pobeda» | ul. Chinabadskaya, u lesoparka «Pobeda» | Latin address re-done after Russian fix |
| 730 | 173 | address | у л. Навои | ул. Навои | OCR split letters joined |
| 730 | 173 | address_latin | u l. Navoi | ul. Navoi | Latin address re-done after Russian fix |
| 739 | 174 | address | у л. К. М аркса, 36 | ул. К. Маркса, 36 | OCR split letters joined |
| 739 | 174 | address_latin | u l. K. M arksa, 36 | ul. K. Marksa, 36 | Latin address re-done after Russian fix |
| 741 | 174 | address | ул. П уш кина, 33 | ул. Пушкина, 33 | OCR split letters joined |
| 741 | 174 | address_latin | ul. P ush kina, 33 | ul. Pushkina, 33 | Latin address re-done after Russian fix |
| 757 | 131 | (row) | — | added | GPT-6 skipped it; copied from OCR text p.131 |
| 758 | 131 | (row) | — | added | GPT-6 skipped it; copied from OCR text p.131 |
| 759 | 131 | (row) | — | added | GPT-6 skipped it; copied from OCR text p.131 |

## Rules I decided on
- "там же" → copy the earlier address into `address`; keep «там же» in `notes`
- Shared buildings → one row per institution, same address repeated; jittered on the map so each stays clickable
- Phone-only entries (no address) → keep the row, `address` = NA, listed in `missing_fields`; not mapped (13 rows)
- OCR errors (e.g. "И" for 11) → fix only when the pattern is confirmed on a scan; everything else stays as printed
