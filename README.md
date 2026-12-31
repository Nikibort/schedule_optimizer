# Eight Weeks on Tour

An integer programming model for optimizing professional tennis tournament selection over an eight-week period.

The model maximizes expected ranking points under a $2,500 airfare budget and a fatigue constraint of 10, starting and ending at the player's home base in Doha, Qatar. Exactly one option is selected each week: either a tournament or a rest week.

## Results

- 34 expected ranking points
- $2,400 in airfare
- Peak fatigue of 9/10
- Seven tournaments and one rest week

## Implementation

Python, AMPL and HiGHS.

## Model inputs

### Tournament points and fatigue parameters

Expected ranking points and fatigue increments are subjective estimates based on my own competitive experience. Fatigue accumulates when playing and resets to zero during a rest week at home.

| Tournament | Location | Expected points | Fatigue increment |
|---|---|---:|---:|
| MON15 | Monastir, Tunisia | 3 | 4 |
| KAZ15 | Oskemen, Kazakhstan | 7 | 2 |
| DOH15 | Doha, Qatar | 3 | 1 |
| DOH25 | Doha, Qatar | 4 | 1 |
| FER15 | Fergana, Uzbekistan | 5 | 3 |
| FER25 | Fergana, Uzbekistan | 5 | 3 |
| SHA15 | Sharm El Sheikh, Egypt | 3 | 5 |
| VAL25 | Valencia, Spain | 2 | 2 |
| ANT15 | Antalya, Turkey | 2 | 3 |
| ANT25 | Antalya, Turkey | 2 | 3 |
| ITA25 | San Gregorio near Catania, Italy | 2 | 2 |
| POR25 | Vale do Lobo, Portugal | 6 | 2 |
| BHU25 | Bhubaneswar, India | 8 | 6 |
| MON25 | Monastir, Tunisia | 3 | 3 |
| GWA15 | Gwalior, India | 5 | 6 |
| REST | Doha, Qatar (home base) | 0 | 0 |

### One-way flight cost matrix (USD)

Rows show departure locations; columns show arrival locations. Airfares are fixed model inputs and may differ by direction. Same-location travel costs $0.

| From / To | DOH | MON | VAL | POR | GWA | FER | BHU | SHA | ITA | ANT | KAZ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| DOH | 0 | 700 | 450 | 600 | 250 | 450 | 200 | 200 | 400 | 150 | 450 |
| MON | 700 | 0 | 150 | 300 | 750 | 650 | 750 | 350 | 150 | 250 | 700 |
| VAL | 500 | 200 | 0 | 50 | 800 | 400 | 700 | 400 | 50 | 400 | 550 |
| POR | 650 | 300 | 150 | 0 | 850 | 750 | 750 | 550 | 350 | 450 | 650 |
| GWA | 500 | 750 | 800 | 850 | 0 | 300 | 150 | 600 | 550 | 600 | 400 |
| FER | 500 | 650 | 700 | 750 | 300 | 0 | 500 | 500 | 600 | 500 | 200 |
| BHU | 150 | 750 | 500 | 750 | 100 | 500 | 0 | 500 | 600 | 600 | 450 |
| SHA | 200 | 350 | 400 | 550 | 600 | 500 | 500 | 0 | 300 | 200 | 450 |
| ITA | 300 | 150 | 200 | 350 | 700 | 600 | 650 | 300 | 0 | 200 | 500 |
| ANT | 150 | 300 | 400 | 450 | 600 | 500 | 600 | 50 | 200 | 0 | 300 |
| KAZ | 400 | 650 | 600 | 700 | 350 | 150 | 400 | 400 | 550 | 250 | 0 |

**Location codes:**
DOH = Doha, Qatar, MON = Monastir, Tunisia, VAL = Valencia, Spain, POR = Vale do Lobo, Portugal, GWA = Gwalior, India, FER = Fergana, Uzbekistan, BHU = Bhubaneswar, India, SHA = Sharm El Sheikh, Egypt, ITA = San Gregorio near Catania, Italy, ANT = Antalya, Turkey, KAZ = Oskemen, Kazakhstan.

## Project materials

- [Case study](case_study.pdf)
- [Jupyter notebook](tennis_schedule.ipynb)
- [Video walkthrough](video_walkthrough.mp4)

## Author

Nikita Bortnichek
