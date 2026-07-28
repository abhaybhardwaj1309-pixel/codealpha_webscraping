# CodeAlpha Web Scraping Project

## About the Project

This project was completed as part of my **CodeAlpha Data Analytics Internship**. The main goal was to learn how to collect data from a website using Python and store it in a structured format for analysis.

For this project, I scraped book information from the **Books to Scrape** website and saved the extracted data into a CSV file.

## Website Used

https://books.toscrape.com/

## Tools & Libraries

- Python
- Requests
- BeautifulSoup
- Pandas

## What This Project Does

The script automatically collects the following details for each book:

- Book Title
- Price
- Rating
- Availability

After collecting the data, it saves everything into a file named **books.csv**.

## Project Files

```
CodeAlpha_WebScraping/
│── scraper.py
│── output.csv
│── README.md
```

## How to Run

1. Install the required libraries:

```bash
pip install requests beautifulsoup4 pandas
```

2. Run the Python script:

```bash
python scraper.py
```

3. After the script finishes, a file named **books.csv** will be created in the project folder.

## What I Learned

While working on this project, I learned how to:

- Send requests to a website
- Read and understand HTML using BeautifulSoup
- Extract useful information from web pages
- Store data using Pandas
- Export data into a CSV file

## Author

**Abhay**

## Internship

**CodeAlpha – Data Analytics Internship**

---

Thank you for checking out my project. Feedback and suggestions are always welcome!