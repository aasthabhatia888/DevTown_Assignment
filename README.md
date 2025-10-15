{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "81a8169d-3524-40f4-860e-81a14923e948",
   "metadata": {},
   "outputs": [],
   "source": [
    "# DevTown Assignment – Web Scraping & EDA\n",
    "\n",
    "## 👩‍💻 Student Details\n",
    "Name: [Aastha Bhatia]  \n",
    "Course: Data Analytics   \n",
    "Submission: Part 1 & Part 2  \n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "0f32025a-4620-4cff-b737-9a2085caaefc",
   "metadata": {},
   "outputs": [],
   "source": [
    "## Overview\n",
    "\n",
    "This project involves scraping publicly available e-commerce-style data and performing exploratory data analysis (EDA) on it.\n",
    "\n",
    "### Parts attempted\n",
    "- **Part 1:** Data Scraping  \n",
    "- **Part 2:** Data Preparation & EDA"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "d4bbe247-a9ed-4244-90b2-a1fc00fc35ef",
   "metadata": {},
   "outputs": [],
   "source": [
    "## Data Source\n",
    "\n",
    "Website: [https://books.toscrape.com](https://books.toscrape.com)  \n",
    "Reason for choosing:  \n",
    "The site is designed for web scraping practice.\n",
    "It provides realistic e-commerce-style data such as book title, price, rating, and image.\n",
    "It contains ~1000 records spread over 50 pages."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "5854f278-81e8-41f8-aaf0-8467a180b05e",
   "metadata": {},
   "outputs": [],
   "source": [
    "##  Tools & Libraries Used\n",
    "\n",
    "- Python  \n",
    "- Requests  \n",
    "- BeautifulSoup  \n",
    "- Pandas  \n",
    "- Matplotlib  \n",
    "- Seaborn"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "1b858c2b-81ce-4200-b038-266135866ece",
   "metadata": {},
   "outputs": [],
   "source": [
    "##  Part 1 – Data Scraping\n",
    "\n",
    "- Scraped data from 50 pages of *BooksToScrape*.\n",
    "- Extracted fields:\n",
    "  - Title\n",
    "  - Price\n",
    "  - Rating\n",
    "  - Image URL\n",
    "- Downloaded all images into the `images/` folder.\n",
    "- Saved structured dataset as `books_data.csv`\n",
    "\n",
    "###  Output Files\n",
    "- `scraper.py` – scraping code  \n",
    "- `books_data.csv` – raw dataset (1000 rows)  \n",
    "- `images/` – folder containing book images  "
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "4a2585fd-090d-4540-8666-c3d61fc1ad0f",
   "metadata": {},
   "outputs": [],
   "source": [
    "## 🔍 Part 2 – Data Preparation & EDA\n",
    "\n",
    "- Cleaned numeric and text fields.\n",
    "-Includes summary statistics\n",
    "- Handled missing values.\n",
    "- Visualized:\n",
    "  - Price distribution\n",
    "  - Rating distribution\n",
    "  - Relationship between price and rating\n",
    "    "
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "9b7125f1-c79c-4643-a63d-335bb9a6329a",
   "metadata": {},
   "outputs": [],
   "source": [
    "## 💾 Files Included\n",
    "\n",
    "| File | Description |\n",
    "|------|--------------|\n",
    "| `scraper.py` | Python script to scrape all book data |\n",
    "| `eda.ipynb` | Notebook with cleaning and analysis |\n",
    "| `books_data.csv` | Raw scraped data |\n",
    "| `books_data_clean.csv` | Cleaned data after preprocessing |\n",
    "| `requirements.txt` | Python libraries used |\n",
    "| `README.md` | Project documentation |"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "4d043475-9bd3-4ee9-8276-f7e275571ec4",
   "metadata": {},
   "outputs": [],
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.12.7"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
