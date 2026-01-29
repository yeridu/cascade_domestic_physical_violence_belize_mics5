# MICS5 Belize Data

## Required Files

This folder should contain the following SPSS data files from the Belize MICS5 (2015-2016) survey:

| File | Description | Key Variables |
|------|-------------|---------------|
| `hh.sav` | Household questionnaire | HH1, HH2, HH7 (district), HC1C (ethnicity) |
| `hl.sav` | Household listing | HH1, HH2, HL1, ED4A (education) |
| `wm.sav` | Women 15-49 years | HH1, HH2, LN, DV1A-H, WB2, MA1, MT4, HA4 |
| `mn.sav` | Men 15-49 years | HH1, HH2, LN, MDV1A-H, MWB2, MMA1, MMT4, MHA4 |
| `bh.sav` | Birth history | HH1, HH2, LN (optional for this analysis) |
| `ch.sav` | Children under 5 | HH1, HH2, LN (optional for this analysis) |

## How to Obtain the Data

### Step 1: Access MICS Website
Visit the UNICEF MICS Survey Finder:
- https://mics.unicef.org/surveys

### Step 2: Find Belize MICS5
1. Use the search function or filters
2. Select "Americas" region
3. Select "Belize"
4. Choose "MICS5" (2015-2016)

### Step 3: Register and Request Access
1. Create an account on the MICS data portal
2. Complete the data request form
3. Specify your research purpose
4. Agree to the data use terms

### Step 4: Download Data
Once approved (usually 1-2 business days):
1. Download the SPSS (.sav) format files
2. Place all files in this folder (`data/raw/`)

## Alternative: Statistical Institute of Belize
You can also request data directly from the Statistical Institute of Belize:
- Website: https://sib.org.bz/
- MICS metadata: https://sib.org.bz/data-portals/documentation/mics-5-metadata/

## Data Use Agreement

By using MICS data, you agree to:
- Use data only for statistical and scientific research
- Not attempt to identify individual respondents
- Cite UNICEF and the Statistical Institute of Belize in publications
- Not redistribute the data without permission

## Questions?

For technical questions about MICS data:
- Email: micsdata@unicef.org
- Website: https://mics.unicef.org/

## Note

The raw data files are excluded from version control via `.gitignore` to comply with data use agreements. Each user must obtain their own copy of the data.
