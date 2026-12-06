# Prompt log

One entry per attempt. Save the LLM's raw output in `raw_llm_output/` (e.g. `p176_v1.csv`).

## v1
- Date: 2026-12-06
- Model: Claude Opus 5.5 (run inside Claude project thread)
- Pages: printed p. 176 (PDF p. 181)
- Prompt (my text, plus file paths):

```
this is a 1957 soviet city guide in russian. please output the columns as outlined in the csv file + add a transliteration of the name to latin alphabet column. one establishment counts as one row. fill category/subcategory from the headings above each entry. copy the text as printed and don't translatte, guess or fix things. when a field is missing, leave a missing mark, and add an extra column next to it.

Input text: /Users/ibrohimiskandarov/Desktop/portfolio/30 day mapping challenge/2026/Day 10 Tashkent 1957/Tashkent-1957_OCR.txt, lines 4077–4111 (printed p. 176)
CSV file with the columns: /Users/ibrohimiskandarov/Desktop/portfolio/30 day mapping challenge/2026/Day 10 Tashkent 1957/tashkent_1957_listings.csv
Save output to: /Users/ibrohimiskandarov/Desktop/portfolio/30 day mapping challenge/2026/Day 10 Tashkent 1957/raw_llm_output/p176_v1.csv
```

- Output: 17 rows, `raw_llm_output/p176_v1_claude.csv` (renamed from p176_v1.csv after the run)
- How the model read the vague parts: missing mark = `[missing]`; "extra column" = one `missing_fields` column at the end; name_latin placed after name; category = БЫТОВОЕ ОБСЛУЖИВАНИЕ (heading on p. 175); page filled as 176; id numbered 1–17.
- What came out right:
- What went wrong (with examples):
- What I'll change in v2:

## v2

### GPT-6 full-guide OCR prompt

```
Turn this 1957 Russian city guide (pp. 129–185) into a CSV. Use the template’s columns and make one row per establishment. If a line lists several shops, split them into separate rows and put the goods they sell in `notes`. For numbered branches, use the group name and number, like «Гастроном» № 1. Skip the index, emergency numbers and route descriptions.

Copy the Russian as given, including OCR mistakes. Use the all-caps section heading for `category` and the smaller heading for `subcategory`. For «там же», copy the earlier address if it’s clear and keep «там же» in `notes`. The page number at the bottom belongs to the text above it. If it’s missing, fill it in only when the surrounding pages make it clear. Drop «тел.» and separate phone numbers with `; `.

Use `NA` for missing values. In `missing_fields`, list only missing `name`, `address` or `phone` fields. Add `name_latin` and `address_latin` for transliterations and `name_en` for the English name. Leave `street_today` blank. For `layer`, use Government, Education & science, Culture & leisure, Health, Services & trade, or Transport & communications.

Fix only major extraction mistakes. After saving, flag the most important issues in 100 words max.

Input: `spravochny_razdel_pp129-185.txt`\
Template: `tashkent_1957_listings.csv`\
Output: `raw_llm_output/all_v2_<model>.csv`
```

### GPT-6 scan prompts

One printed page per extraction. The input line above is the only prompt change. Filenames below identify the three saved page outputs.

- Input: the attached screenshot(s) of printed page(s) [176] of the guide. Read the text from the image, not from any OCR. Each page number is printed at the bottom of the page.
- Input: the attached screenshot(s) of printed page(s) [177] of the guide. Read the text from the image, not from any OCR. Each page number is printed at the bottom of the page.
- Input: the attached screenshot(s) of printed page(s) [141] of the guide. Read the text from the image, not from any OCR. Each page number is printed at the bottom of the page.

# Model comparison

I checked the 55 listings directly against the three scans before comparing the CSVs. The scans are from printed pp. 176, 177, and 141 (PDF pp. 181, 182, and 146). Each fresh GPT-6.2 Sol CLI request used one image, the CSV template, and the v2 prompt with its input line replaced. The CLI rejected the bare `gpt-6` model ID, so the screenshot runs used the configured `gpt-6.2-sol` model. The existing OCR outputs cover the whole guide, so they have preceding-page context. None of the three images shows the inherited all-caps heading. Row counts and source-field accuracy measure different things.

Address scores allow punctuation and whitespace differences. I spot-checked the Latin addresses for Tashunivermag, «Гастроном» № 11, and the regional statistical office against the Russian. The screenshot transliterations reflect the scan, while the OCR output carries through split street words or `Navey` where the source reads `Navoi`. Phone scores include extensions and count them only when they appear in `phone`. A correctly missing field counts as a match. The last column gives the scan evidence and flags meaningful text or field-boundary errors.

| Input and model | Printed page | Listings found / scan | Addresses | Phone fields | Scan evidence |
| --- | ---: | ---: | ---: | ---: | --- |
| GPT-6 full-guide OCR | 176 | 17/17 | 16/17 | 17/17 | The station restaurant address says `Вокзальная площадь`. The CSV has `плошадь`. It also has split words and drops the first tram from the Tashunivermag transit field. |
| GPT-6.2 Sol screenshot | 176 | 17/17 | 17/17 | 15/17 | Recovered `площадь`, the clean Tashunivermag address and the complete tram list. Put the station restaurant's `32—04` and `32—92` and the airport restaurant's `126` in notes, so two phone cells are incomplete. |
| GPT-6 full-guide OCR | 177 | 19/19 | 19/19 | 19/19 | All branch splits match. For «Гастроном» № 11 the scan says `трамв. 8, 11`. The CSV has `трамв. 8, И`. It also has `трэдов.` for № 1. |
| GPT-6.2 Sol screenshot | 177 | 19/19 | 19/19 | 19/19 | Read both tram entries correctly and kept all 19 branch splits. Promoted the grocery-store subheading to `category`. |
| GPT-6 full-guide OCR | 141 | 19/19 | 18/19 | 19/19 | Resolved and recorded all 13 «там же» references. The statistical office address has `Навей` in place of `Навои`. |
| GPT-6.2 Sol screenshot | 141 | 19/19 | 19/19 | 19/19 | Recovered `Навои` for the statistical office and resolved all 13 «там же» references. Promoted the offices subheading to `category`. |
| Gemini full-guide OCR (existing output) | 176 | 17/17 | 15/17 | 16/17 | Found the Voentorg shop inside a prose fragment in `name` and lost `ул.` from its address. The Tashunivermag phone field contains tram numbers. |
| Gemini full-guide OCR (existing output) | 177 | 19/19 | 19/19 | 19/19 | Retained both OCR tram errors. Four numbered rows have bare numbers (Кировского № 10, Фрунзенского № 49 and № 78, Центрального № 66). |
| Gemini full-guide OCR (existing output) | 141 | 19/19 | 18/19 | 19/19 | Resolved and recorded all 13 «там же» references. The statistical office address repeats the OCR spelling `Навей`. |

The scan inputs for [p. 176](raw_llm_output/screenshot_inputs/p176.png), [p. 177](raw_llm_output/screenshot_inputs/p177.png), and [p. 141](raw_llm_output/screenshot_inputs/p141.png) and the corresponding CSVs for [p. 176](raw_llm_output/p176_v2_screenshot_gpt-6.csv), [p. 177](raw_llm_output/p177_v2_screenshot_gpt-6.csv), and [p. 141](raw_llm_output/p141_v2_screenshot_gpt-6.csv) are saved with the raw runs. The p. 176 CSV was recovered unchanged from the model's validated CSV output after the CLI session's read-only sandbox blocked its save. Gemini was assessed using the existing full-guide OCR file.

**Choice for the full run.** Keep the GPT-6 full-guide CSV as the working dataset and use the scans to verify specific corrections before geocoding. Both GPT runs found all 55 listings. The screenshot CSVs improved address fidelity from 53/55 to 55/55 and recovered tram 11, while their phone-field score fell from 55/55 to 53/55 because extensions went into notes. The full-guide OCR run preserved the section hierarchy using the preceding pages. This is a three-page source check of the two workflows. The input format and amount of page context both differ, so the results cannot isolate the effect of replacing OCR with an image.
