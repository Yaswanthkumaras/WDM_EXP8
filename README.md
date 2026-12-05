### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### Name: YASWANTH KUMAR AS
### Register number: 212224230310
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```PYTHON

from bs4 import BeautifulSoup
import requests
import matplotlib.pyplot as plt

query = input("Enter product to search: ").lower()

url = "https://webscraper.io/test-sites/e-commerce/static/computers/laptops"

response = requests.get(url)
soup = BeautifulSoup(response.text, "html.parser")

products = soup.find_all("div", class_="thumbnail")

names = []
prices = []

for p in products:
    title = p.find("a", class_="title").text.strip()

    if query in title.lower():
        price = p.find("h4", class_="price").text.strip()
        desc = p.find("p", class_="description").text.strip()
        rating = p.find("p", {"data-rating": True})["data-rating"]
        review = p.find("span", itemprop="reviewCount").text.strip()

        print("\nName:", title)
        print("Price:", price)
        print("Description:", desc)
        print("Rating:", rating)
        print("Reviews:", review)

        names.append(title)
        prices.append(float(price.replace("$", "")))

print("\nTotal Products:", len(names))

if names:
    plt.bar(names, prices)
    plt.xlabel("Product Name")
    plt.ylabel("Price ($)")
    plt.title("Product Price Comparison")
    plt.tight_layout()
    plt.show()
else:
    print("No products found")


```

### Output:
<img width="638" height="315" alt="image" src="https://github.com/user-attachments/assets/1e8a69a6-a0e1-4e53-bcb9-a98d068731db" />


### Result:
Hence ,performing Web Scraping on Amazon using (beautifulsoup) Python has been done successfully.
