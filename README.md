# Madplan-generator med tilbudsjagt

Prototype til en app der: henter tilbudsdata fra supermarkeder → matcher dem
mod en opskriftsdatabase → bygger en ugentlig madplan → genererer en
indkøbsliste med pris pr. portion og næringsindhold.

## Filer

- `scraper.py` — henter tilbudsdata (se **juridisk note** nedenfor)
- `recipes_db.py` — opskriftsdatabase (ingredienser, næring, fremgangsmåde)
- `planner.py` — matcher opskrifter mod tilbud, bygger ugeplan + indkøbsliste
- `webapp-demo.jsx` — frontend-demo I kan vise frem/pitche med (kører på mock-data)

## Automatisk ugentlig opdatering

`madplan-generator.html` forsøger ved hver indlæsning at hente `offers.json`
(samme mappe som HTML-filen). Findes filen ikke, eller fejler hentningen,
falder siden automatisk tilbage til de indbyggede eksempeldata — den går
altså aldrig i stykker, selv uden live-data.

For at få nye tilbud automatisk hver uge:

1. Læg hele `madplan-app`-mappen (inkl. `.github/workflows/update-offers.yml`)
   i et GitHub-repo.
2. Aktivér **GitHub Pages** for repo'et (Settings → Pages → Deploy from branch),
   så `madplan-generator.html` og `offers.json` bliver serveret fra samme sted.
3. Workflowet `update-offers.yml` kører automatisk hver mandag kl. 06:00 UTC,
   kalder `scraper.py` og committer et nyt `offers.json`. Det kan også
   startes manuelt under fanen **Actions** på GitHub.
4. Næste gang nogen åbner siden, henter den automatisk det friske
   `offers.json` — ingen manuel handling nødvendig.

Statuslinjen øverst på siden viser om der vises **live tilbud** (grøn) eller
**eksempeldata** (rød), så det altid er tydeligt hvad brugeren ser.

Husk stadig den juridiske note ovenfor: skift `scraper.py`'s datakilde ud,
før I kører dette i produktion med rigtige kunder.

## Kør backend lokalt

```bash
pip install requests
python planner.py          # kører en demo-uge uden live-data
python scraper.py --query "hakket oksekød" --lat 55.6761 --lng 12.5683
```

## Juridisk note — vigtig før I sælger produktet

`scraper.py` bruger et **uofficielt** endpoint hos Tjek/eTilbudsavis. Det:

1. Kan ændres eller lukkes uden varsel.
2. Er sandsynligvis ikke dækket af en licens til kommerciel brug.

Til et produkt I skal sælge, anbefaler jeg at bruge en licenseret kilde i
stedet, f.eks.:

- **tilbudsdata.dk** (drives af Effectmanager) — tilbyder et betalt API til
  tilbudsdata. Kontakt: support@effectmanager.com.
- En direkte dataaftale med Tjek (der driver eTilbudsavis) eller de enkelte
  kæder.

Skiftet kræver kun at I skriver en ny funktion, der returnerer samme
`Offer`-format som `normalize_offer()` i `scraper.py` — resten af
matching-/planlægningslogikken (`planner.py`) er uafhængig af datakilden.

## Næste skridt, hvis I vil videre

- Læg en rigtig database bag (Postgres) i stedet for Python-lister.
- Byg et lille scheduler-job der henter tilbud 1×/dag pr. postnummer.
- Tilføj brugerprofil (antal personer, allergier, budget) som filter i `planner.py`.
- Kobl `webapp-demo.jsx` til et rigtigt API-endpoint frem for mock-data.
