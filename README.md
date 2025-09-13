# Rental Property Data Entry Automation

This project scrapes rental property data from a Zillow-Clone website and automatically fills a Google Form with the collected information using Selenium.

## Features

- Scrapes property links, addresses, and prices from [Zillow-Clone](https://appbrewery.github.io/Zillow-Clone/)
- Cleans and formats the scraped data
- Automates data entry into a Google Form using Selenium WebDriver

## Requirements

- Python 3.x
- [BeautifulSoup4](https://pypi.org/project/beautifulsoup4/)
- [requests](https://pypi.org/project/requests/)
- [selenium](https://pypi.org/project/selenium/)
- Chrome browser and [ChromeDriver](https://chromedriver.chromium.org/downloads)

## Installation

1. Clone this repository.
2. Install dependencies:
    ```sh
    pip install beautifulsoup4 requests selenium
    ```
3. Download and install ChromeDriver compatible with your Chrome version.

## Usage

1. Replace `"YOUR_GOOGLE_FORM_LINK_HERE"` in [main.py](main.py) with your actual Google Form link.
2. Update the XPath selectors in [main.py](main.py) if your form structure is different.
3. Run the script:
    ```sh
    python main.py
    ```

## Notes

- The script will open a Chrome browser window and fill out the form for each property.
- Make sure your Google Form has three short answer fields for address, price, and link, in that order.

## License

This project is for educational purposes.