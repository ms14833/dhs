# Day 10: Tashkent 1957

DHS Assignment 3. Source: "Ташкент. Краткий справочник-путеводитель" (1957), Справочный раздел, printed pp. 129–186 (PDF page = printed + 5).

- `tashkent_1957_listings.csv`: the dataset (one row per listing)
- `prompt_log.md`: every prompt version and what it got wrong
- `cleaning_log.md`: manual fixes
- `raw_llm_output/`: untouched LLM outputs

Columns: id, name, category (guide heading), subcategory, address, phone, transit (as printed), notes, page (printed), layer (one of ~6 themes).

Order: everyday services pp. 176–185 first, then the rest.

## Codebook (English)

The source is in Russian. Russian columns are copied as printed; English/Latin columns are added for readers who don't read Cyrillic.

| Column | Meaning |
|---|---|
| id | Row number |
| name | Name as printed (Russian) |
| name_latin | Name in Latin letters |
| name_en | English translation of the name (planned) |
| category | Main section heading in the guide (ALL CAPS), Russian |
| subcategory | Smaller heading under it, e.g. "Кафе" (Cafés), Russian |
| address | Address as printed (Russian, 1957 street names) |
| address_latin | Address in Latin letters (planned) |
| street_today | Current name of the street, for geocoding (planned) |
| phone | Phone number(s) as printed |
| transit | Nearby public transport lines as printed |
| notes | Anything unclear: OCR problems, "там же", guesses |
| page | Printed page number in the guide (PDF page = printed + 5) |
| layer | Map theme, in English: Government; Education & science; Culture & leisure; Health; Services & trade; Transport & communications |

### Glossary

| Russian | English |
|---|---|
| ул. (улица) | street |
| пл. (площадь) | square |
| пер. (переулок) | lane |
| пр. (проспект) | avenue |
| уг. (угол) | corner of |
| сквер | small public garden |
| тел. | phone |
| трамв. | tram lines |
| тролл. | trolleybus lines |
| авт. | bus lines |
| там же | "same place", i.e. same address as the entry above |
| № | number (e.g. shop No. 1) |
| УзССР | Uzbek SSR |
