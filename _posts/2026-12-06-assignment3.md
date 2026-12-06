---
title: "Assignment #3"
sitemap: false
date: 2026-12-06
tags:
- Assignment
---

## 2. The Source

*Ташкент. Краткий справочник-путеводитель* (*Tashkent: A Short Reference Guide*, 1957) is a small Soviet guidebook. Its last section, the **Справочный раздел** (reference section, printed pp. 129–185), is a directory of the city: ministries, institutes, theatres, parks, hospitals, shops, cafés, bathhouses, taxi stands. Most entries follow one pattern:

> «Фергана», ул. К. Маркса, 27, тел. 34374 (трамв. 8, 10, 11; тролл. 1, 4; авт. 2, 3).
> *("Fergana" restaurant, Karl Marx St. 27, phone 34374, trams 8, 10, 11; trolleybuses 1, 4; buses 2, 3.)*

That pattern makes it a good fit for LLM extraction: a name, a street address, a phone number and nearby transit lines for each place, roughly 750 places in total. It also shows Tashkent nine years before the 1966 earthquake rebuilt much of the centre.

![p. 176 of the guide]({{ '/assets/A3/p176.png' | relative_url }})
*Printed p. 176: cafés and restaurants.*

The hard parts:
- OCR noise. I worked from an OCR text copy. It splits letters ("у л. К. М аркса"), reads 11 as "И", and loses some page numbers.
- Meaning in the layout. A heading tells you what an entry is: "Кукол" alone means the Puppet Theatre only because it sits under *Театры*. «там же» ("same place") points to the address above.

## 3. Data Model

One row per place. Russian columns are copied as printed; Latin and English columns are added because my partner, who does the geocoding and map, doesn't read Russian.

| Column | Meaning |
|---|---|
| `name`, `name_latin`, `name_en` | Name as printed, transliterated, translated |
| `category`, `subcategory` | Section heading and smaller heading from the guide |
| `address`, `address_latin` | Address as printed (1957 street names), transliterated |
| `street_today` | Current street name, filled later from renaming lists |
| `phone` | Phone number(s), without "тел." |
| `transit` | Tram / trolleybus / bus lines as printed |
| `notes` | Goods sold (shop index), or «там же» |
| `page` | Printed page |
| `layer` | One of 6 map themes: Government; Education & science; Culture & leisure; Health; Services & trade; Transport & communications |
| `missing_fields` | Which of name / address / phone is missing (`NA`) |

The Latin and English columns are there so my partner could geocode and read the data without knowing Cyrillic. `layer` is a fixed list of six so the map has a small, readable legend, while `category` and `subcategory` keep the guide's own, much finer headings. Creating these columns meant making assumptions: that a translated name like "Council of Ministers of the Uzbek SSR" is close enough to the Soviet original, that every place belongs in exactly one of my six themes (a café in a park could be "Culture & leisure" or "Services & trade"), and that a 1957 street can be matched to one street today.

## 4. Semi-automated Extraction

### v1: a first prompt on one page

I started with p. 176 (17 cafés and restaurants):

```
this is a 1957 soviet city guide in russian. please output the columns as outlined in the csv file + add a transliteration of the name to latin alphabet column. one establishment counts as one row. fill category/subcategory from the headings above each entry. copy the text as printed and don't translatte, guess or fix things. when a field is missing, leave a missing mark, and add an extra column next to it.
```

All three models (ChatGPT, Claude, Gemini) found the 17 rows, but each read the vague parts its own way. Then I ran the same prompt on the whole reference section at once. All three returned over 700 rows (ChatGPT 758, Claude 769, Gemini 735), but they disagreed on the row count for 25 of 51 pages. The main problems:

- «там же» copied as an address (35 rows), so those places have no real location.
- The 11 → "И" and split-letter OCR errors carried straight through.
- Numbered branches named just "№ 1"; Gemini named 7 taxi stands "Ул" (from "Ул. Энгельса…").
- Phone format differed by model (with or without "тел.").
- The vague "missing mark + extra column" produced three different layouts.

The easy parts came out right in every model: names, addresses and phone numbers on clean lines like «Фергана». What surprised me was how differently three models read the same instruction. "Leave a missing mark" became three different marks, and "copy as printed" meant that «там же» was copied as if it were an address. The problems were not about reading Russian but about decisions I had left open, so the second prompt had to make those decisions for the model.

### v2: explicit rules

```
Turn this 1957 Russian city guide (pp. 129–185) into a CSV. Use the template's columns and make one row per establishment. If a line lists several shops, split them into separate rows and put the goods they sell in `notes`. For numbered branches, use the group name and number, like «Гастроном» № 1. Skip the index, emergency numbers and route descriptions.

Copy the Russian as given, including OCR mistakes. Use the all-caps section heading for `category` and the smaller heading for `subcategory`. For «там же», copy the earlier address if it's clear and keep «там же» in `notes`. The page number at the bottom belongs to the text above it. If it's missing, fill it in only when the surrounding pages make it clear. Drop «тел.» and separate phone numbers with `; `.

Use `NA` for missing values. In `missing_fields`, list only missing `name`, `address` or `phone` fields. Add `name_latin` and `address_latin` for transliterations and `name_en` for the English name. Leave `street_today` blank. For `layer`, use Government, Education & science, Culture & leisure, Health, Services & trade, or Transport & communications.

Fix only major extraction mistakes. After saving, flag the most important issues in 100 words max.
```

Each v1 problem became a rule: «там же», numbered branches, the shop index, phone format, one missing mark, and the two heading levels. I ran v2 with GPT-6 (756 rows) and Gemini 4 Hydrogen (766 rows). Both fixed «там же», phones, branches and the "Ул" names. The big difference was English: Gemini left `name_en` as a transliteration in 252 rows (e.g. "Sovet Ministrov UzSSR" instead of "Council of Ministers of the Uzbek SSR"), which my partner couldn't use.

### Checking against the scans

The brief asks for page screenshots rather than the whole document, so I checked 55 listings on three scanned pages (pp. 141, 176, 177) by hand. I also re-ran v2 on each screenshot alone (GPT-6.2 Sol), changing only the input line.

| Input and model | Pages | Listings found | Addresses correct | Phones correct |
|---|---|---:|---:|---:|
| GPT-6, whole-section OCR text | 141, 176, 177 | 55/55 | 53/55 | 55/55 |
| GPT-6.2 Sol, one screenshot per page | 141, 176, 177 | 55/55 | 55/55 | 53/55 |
| Gemini, whole-section OCR text | 141, 176, 177 | 55/55 | 52/55 | 54/55 |

Screenshots fixed the OCR errors ("Навей" → Навои, "8, И" → 8, 11, "плошадь" → площадь). But on a single page the model can't see the heading from the page before, so it promoted subheadings to `category`, and it put phone extensions in `notes`. Input format and page context both changed, so this check can't isolate the effect of the image alone.

I kept GPT-6's whole-section output as the working dataset: it found every listing, kept the section structure, and gave usable English names. Its errors were few and countable, so I fixed them by hand.

Most of the "engineering" was not wording but writing down decisions. Once the rules were explicit, the automation was good: on the 55 listings I checked, GPT-6 found every listing and got 53 addresses and all 55 phone numbers right. Producing ~750 rows by hand would have taken days.

There are multiple drawbacks to this. The models agreed on simple rows and split on structure: headings, «там же», numbered branches. The same prompt gave different row counts in different models and runs, so a result cannot be reproduced exactly. The model also copies the OCR errors faithfully, which is what I asked for but means the errors survive unless someone checks. And three checked pages are a small sample next to 759 rows, so the real error rate is an estimate. Finally, no prompt can fix the source: the 1957 guide is an official Soviet publication that chose which places deserved to be listed.

### Cleaning

From GPT-6's 756 rows to the final 759 rows (full log in [cleaning_log.md](https://github.com/I-brohim/dhs/tree/master/assets/A3)):

- 11 read as "И" in tram lists: fixed in about 30 rows (pattern confirmed on the p. 177 scan).
- Split letters joined in 8 addresses ("у л. К. М аркса" → ул. К. Маркса) and their Latin versions.
- Scan-checked fixes: Навей → Навои, плошадь → площадь, the lost tram list for Ташунивермаг, "трэдов." → трамв.
- 3 information desks GPT-6 skipped on p. 131 added from the text.

| Layer | Rows |
|---|---:|
| Government | 198 |
| Culture & leisure | 198 |
| Services & trade | 194 |
| Transport & communications | 76 |
| Education & science | 75 |
| Health | 18 |

746 rows have an address. 34 share an address through «там же», and 98 give a landmark or square instead of a house number. street_today is the next step for geocoding.

I fixed only clear OCR errors (split letters, 11 read as "И", misread letters confirmed on a scan) and left everything else as printed. For «там же», the row gets the earlier address and keeps «там же» in notes. Places that share a building stay as separate rows with the same address. The 13 entries with only a phone number, mostly information desks, keep NA as their address and will not appear on the map.

The dataset, prompts and logs are in the [assets/A3 folder](https://github.com/I-brohim/dhs/tree/master/assets/A3).

## 5. Mapping

Turning our 759 extracted 1957 Tashkent listings into an interactive six-layer Leaflet map required translating historical Soviet addresses into coordinates modern geocoders could read. Since dozens of streets were renamed after 1957, we first merged our crosswalk into a new “geocodable_address” column: this required swapping in modern Uzbek Latin street names for 480 rows while keeping the original Russian addresses intact and adding “Tashkent, Uzbekistan” to anchor every query. Geocoding itself was uneven and required going through 3 different geocoding services. 

First, Nominatim worked only for 292 entries until a “HTTP 629” error showed up. Then, we tried Photon (a free, open-source geocoding API built on OpenStreetMap data), but that also timed out after geocoding 219 unique addresses. Finally, using ArcGIS World Geocoding Service, we finished the remaining 256 addresses. Auditing the output after all was said and done revealed 59 pins misfired outside Tashkent (including ministries sent 271 km away to Samarqand, plus Olmaliq and Angren). Additionally, 310 rows of our geocoded data were strangely stacked onto a single downtown point. It turns out that this occurs when a geocoder cannot recognize the street name in a single-line address string and defaults to the city's generic center point instead of returning a blank result. Blanking those bad coordinates, while also retaining all 759 rows in our published CSV, left 351 verified in-Tashkent points, plotted across six toggleable layers with light 20-meter jitter so co-located institutions stay clickable.

<iframe
  src="{{ '/assets/A3/tashkent_1957_map.html' | relative_url }}"
  width="100%"
  height="600"
  style="border: none;">
</iframe>
*The geocoded listings, coloured by the six layers. Use the panel at top right to switch base maps (streets, light, satellite) and turn layers on or off. [Open full screen]({{ '/assets/A3/tashkent_1957_map.html' | relative_url }}).*

Once mapped, the cleaned points reveal a sharply centralized Soviet city. Nearly half of all mappable listings (163 points, or 46.4%) fall within 2 km of Amir Temur Square (then known as Revolution Square), and 81.2% (285 points) sit within 5 km, tightly enclosed by the inner ring road (called Kichik Halqa Yo'li). An east-west divide stands out just as clearly: points concentrate heavily east of the Anhor Canal across the planned imperial and Soviet grid, whereas older northwestern quarters like Shayxontohur and outer districts such as Chilonzor, Sergeli, and Bektemir appear sparse. Instead of dispersing evenly, listings trace distinct linear corridors along major avenues: most densely along Navoiy (48 points), Mustaqillik (formerly Pushkin, 28), Shahrisabz (20), Shota Rustaveli (17), Buyuk Turon (formerly Lenina, 15), Istiqlol (15), and Amir Temur (formerly Engels and Proletarskaya, 14). Functionally, “Government” offices anchor the administrative core around Navoiy, Matbuotchilar, and Buyuk Turon, while “Culture & leisure” venues cluster along Amir Temur and Shahrisabz, and “Services & trade” extend southwest along Shota Rustaveli toward Yakkasaroy.

## 6. Reflection

Lastly, examining what survived onto the map illustrates Kitchin and Lauriault's core argument in “Toward Critical Data Studies”: that raw data is an oxymoron, and datasets are always “cooked” by the socio-technical data assemblages that produce them. Two nested assemblages shaped our final output. Firstly, it is the 1957 State Publishing House of the Uzbek SSR that originally decided which institutions warranted inclusion in their state reference guide. This resulted in the privileging of ministries, official cultural venues, and numbered street addresses over informal neighborhood life. Secondly, our digital pipeline (OCR, LLM extraction, rate-limited modern geocoding APIs, and post-hoc filtering) further determined what remained visible. That attrition is anything but neutral. While “Government” (86.9%, 172 of 198 rows) and “Education & science” (85.3%, 64 of 75) survived mostly intact, “Culture & leisure” dropped to 31.3%, “Services & trade” to 20.6%, “Health” to 16.7%, and “Transport & communications” to 13.2%. Because later directory sections got stacked onto a central point in the city and because shops, markets, and taxi stands often relied on vernacular landmarks (e.g., “by the gates of Alay Market”) instead of formal house numbers, everyday services disappeared disproportionately. As Kitchin and Lauriault emphasize, data assemblages exercise power/knowledge by shaping what questions can be asked and what answers appear self-evident: a viewer inspecting this map without its lineage could mistake a geocoding artifact for an actual shortage of clinics or transport in 1957 Tashkent. Even our six thematic layers act as a classification scheme that frames how readers interpret the city.

This pattern mirrors our findings in Assignment 2 on Ross Goodwin's 1 the Road. There, automated NER (spaCy) and an LLM paired with GeoNames scattered an American East Coast road trip across points in Europe and Australia because of matching ambiguous names to global defaults. In Tashkent, even with a real historical directory, automated geocoders made the same context-blind errors: sending central offices to Samarqand or collapsing 233 addresses onto one point in the center of the city. Across both assignments, automation speeds up production, yet maps still project a false aura of precision unless human auditing intervenes.

Scaling this workflow across the entire 1957 guide (or longitudinally across directories from the 1930s, 1957, post-1966 earthquake reconstruction, and post-1991 independence) would turn a static snapshot into a spatial history of urban transformation. We could track aspects like how the 1966 earthquake rebuilt Tashkent's center, how services expanded into outer districts like Chilonzor, and how waves of renaming rewrote civic memory. Yet, scaling up would also multiply the friction we hit at 759 rows: API rate limits, missing historical streets, and uneven survival across categories would demand a dedicated historical gazetteer rather than off-the-shelf contemporary geocoders.

## References

Gregory, I., Donaldson, C., Hardie, A., & Rayson, P. (2018). Modelling space in historical texts. In J. Flanders & F. Jannidis (Eds.), *The Shape of Data in Digital Humanities* (pp. 133–149). Routledge.

Kitchin, R., & Lauriault, T. P. (2018). Toward critical data studies: Charting and unpacking data assemblages and their work. In J. Thatcher, J. Eckert, & A. Shears (Eds.), *Thinking Big Data in Geography: New Regimes, New Research* (pp. 3–20). University of Nebraska Press.

Stewart, S. D., & Sinha, S. (2025). Retrieving information from unstructured historical sources using large language models. *Computational Humanities Research*, 1, e17. https://doi.org/10.1017/chr.2025.10019

*Ташкент. Краткий справочник-путеводитель.* (1957). Ташкент.

*READY FOR GRADING*