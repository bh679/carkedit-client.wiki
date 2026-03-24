[Home](Home) › Card Illustrations

# Card Illustrations

Card artwork for each deck is stored as local JPG files, named by `illustrationKey` and excluded from version control.

---

## Storage Location

```
assets/illustrations/
  die/     ← 48 JPGs for DIE deck cards
```

The `assets/illustrations/` directory is listed in `.gitignore`. Images must be copied manually to each environment (see [Setup](#setup) below).

---

## Naming Convention

Each file is named after the card's `illustrationKey` field in the corresponding JSON data file:

```
assets/illustrations/die/<illustrationKey>.jpg
```

Example:
```
assets/illustrations/die/died-car-accident.jpg
assets/illustrations/die/q-pick-best-way-to-die.jpg
assets/illustrations/die/split-camels-or-whale.jpg
```

The `illustrationKey` for every card is defined in `js/data/cards/die.json` (and `live.json`, `bye.json` for the other decks).

---

## DIE Deck — Full Illustration List

| illustrationKey | Card Title |
|---|---|
| `died-eating-old-leftovers` | Died by Eating Five-Week Old Leftovers |
| `died-drowning-snorkelling` | Died by Drowning While Snorkelling |
| `died-confusing-left-right` | Died by Confusing Left & Right |
| `died-old-age-family` | Died of Old Age Surrounded by Family |
| `died-falling-cliff` | Died Falling off a Cliff |
| `died-cooking-chilli-sauce` | Died While Cooking the World's Hottest Chilli Sauce |
| `died-car-accident` | Died in a Car Accident |
| `died-plane-crash` | Died in a Plane Crash |
| `died-long-illness` | Died from Long Battle with Awful Illness |
| `died-global-warming` | Died Because of Global Warming |
| `died-drug-alcohol-abuse` | Died from Drug & Alcohol Abuse |
| `died-accidental-shooting` | Died from Accidental Shooting |
| `died-alone-care-home` | Died Alone in a Care Home |
| `murdered-by-player-right` | Murdered by Player to Your Right |
| `died-strangulation-octopus` | Died from Strangulation by Octopus |
| `died-peanut-allergy-vacation` | Died from Peanut Allergy on Vacation |
| `died-pneumonia` | Died from Pneumonia |
| `died-stabbed-psycho-shower` | Died Being Stabbed by a Psycho in the Shower |
| `died-forgot-safe-word` | Died by Forgetting the Safe Word |
| `died-falling-anvil` | Died Under Falling Anvil Roadrunner-Style |
| `died-sleeping-own-bed` | Died Sleeping Peacefully in Your Own Bed |
| `died-snake-handling-ceremony` | Died Taking Part in a Snake Handling Ceremony |
| `died-crocodile-attack` | Died by Crocodile Attack in a Remote River |
| `died-cat-bite-septicaemia` | Died from Septicaemia After Leaving a Cat Bite Untreated |
| `died-heavy-machinery` | Died While Operating Heavy Machinery |
| `died-giant-crab` | Died by Being Ripped in Half by a Giant Crab |
| `died-stepped-on` | Died by Being Stepped On |
| `died-field-sunflowers` | Died Peacefully in a Field of Sunflowers |
| `died-ripped-by-dalmatians` | Died Being Ripped Apart by Dalmatians |
| `q-pick-best-way-to-die` | Pick the Best Way to Die |
| `q-pick-worst-way-to-die` | Pick the Worst Way to Die |
| `q-pick-funniest-way-to-die` | Pick the Funniest Way to Die |
| `q-pick-common-way-to-die` | Pick a Common Way to Die |
| `q-pick-bizarre-way-to-die` | Pick a Bizarre Way to Die |
| `q-pick-gross-way-to-die` | Pick a Gross Way to Die |
| `q-pick-stupid-way-to-die` | Pick a Stupid Way to Die |
| `split-camels-or-whale` | Trampled to Death by Camels or Eaten by a Killer Whale |
| `split-tickled-or-vampires` | Tickled to Death or Bitten by Sexy Vampires |
| `split-heartattack-or-sleep` | A Heart Attack Doing Something You Love or Peacefully in Your Sleep |
| `split-nuked-or-radiation` | Nuked in the Robot Uprising or Survive the Nuke but Die from Radiation |
| `split-laughing-or-toilet` | Laughing Too Much During the Best Meal Ever or On the Toilet After |
| `split-because-sex-or-during` | Because of Sex or During Sex |
| `split-quick-or-slow-death` | A Quick Death or A Slow Death |
| `split-coconut-or-parachute` | Hit on the Head by a Falling Coconut or Skydiving with a Faulty Parachute |
| `split-tsunami-or-volcano` | Washed Away in a Tsunami or Turned to Stone by a Volcanic Blast |
| `split-prepared-or-sudden` | With Time to Prepare or Suddenly Without Warning |
| `split-music-or-movie` | Listening to Your Favourite Music or Watching Your Favourite Movie |
| `split-old-regrets-or-young` | Old with Many Regrets or Young with No Regrets |

---

## Source Files

Images were extracted from the print-ready PDF:
```
FINAL PRESAMPLE - Carked It LDB 64x89 DIE Cards 4mm Rounded Corners 0618 R.pdf
```

Extracted using `pdftoppm` at 200 DPI. Each PDF page (2–49) maps to one card; page 1 is the deck cover and is skipped.

---

## Setup

To set up illustrations on a new machine:

1. Obtain the source PDF(s) from the project assets drive
2. Run the extraction (requires `pdftoppm` from [poppler](https://poppler.freedesktop.org/)):

```bash
mkdir -p /tmp/die-cards assets/illustrations/die

PDF="path/to/DIE-cards.pdf"
pdftoppm -jpeg -r 200 -f 2 -l 49 "$PDF" /tmp/die-cards/card

# Rename pages to illustrationKeys (see mapping in die.json)
# Page N → illustrationKey of card at that position in the PDF
```

Or copy directly from another environment:
```bash
scp user@host:/path/to/assets/illustrations/die/*.jpg assets/illustrations/die/
```

---

## Adding Illustrations for LIVE / BYE Decks

When print PDFs are available for the LIVE and BYE decks:

1. Extract pages using the same `pdftoppm` approach
2. Save to `assets/illustrations/live/` or `assets/illustrations/bye/`
3. Name each file `<illustrationKey>.jpg` matching the key in `live.json` / `bye.json`
4. Update this wiki page with the full illustration list
