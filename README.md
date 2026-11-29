# Star Data Scraper — PRO-C127

Collects astronomy table rows and linked details using Selenium, Requests and Beautiful Soup, then writes `final.csv`.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Provide a Selenium-compatible Chrome setup. Fix the call to undefined `sleep_more_data` so it invokes the detail scraper before running. Source-page structure changes can affect the extraction.

```sh
python -m pip install selenium requests beautifulsoup4
python scrapper.py
```

## Repository contents

- [scrapper.py](scrapper.py)
