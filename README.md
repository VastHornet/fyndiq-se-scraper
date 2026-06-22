[Fyndiq Se Scraper](https://apify.com/lexis-solutions/fyndiq-se-scraper?fpr=data)

![Fyndiq.se Scraper](https://images.apifyusercontent.com/JkLnDW7bKtFy9GhyrBqq5GPTSXfH3YjJVLB_ivolivk/w:1800/cb:1/aHR0cHM6Ly9pLnBvc3RpbWcuY2MvQnYxUUY3WTgvZnkucG5n.webp)

## What does Fyndiq.se Scraper do?

Fyndiq.se Scraper will help you search and extract product data from **fyndiq.se**, a Swedish e-commerce marketplace focused on bargain shopping.

You can extract product details such as titles, prices, SKUs, brands, ratings, stock levels, delivery information, descriptions, images, merchant details, and category breadcrumbs from the website. Fyndiq.se Scraper supports REST API which gives you access to the extracted dataset, enables you to download it in various formats and use it in other applications.

## Fyndiq.se Scraper

Fyndiq.se Scraper allows you to search and extract product data from Fyndiq.se, a comprehensive Swedish e-commerce marketplace offering millions of products across various categories. The scraper supports the REST API which gives you access to the extracted dataset, enables you to download it in various formats, and use it in other applications.

## What data can I extract from Fyndiq.se with a web scraper?

With this web scraping tool, you can extract the following data from Fyndiq.se:

| 📦 Product title | 💰 Price |
| --- | --- |
| 🏷️ SKU | 🆔 Product ID |
| 🏢 Brand | 🏪 Merchant name |
| ⭐ Rating count | 📊 Average rating |
| 📦 Stock level | ✅ Product status |
| 🚚 Delivery type | 📅 Min/Max delivery dates |
| 📝 Description | 🖼️ Product images |
| 🗂️ Category breadcrumbs | 🌍 Climate compensation info |
| 📋 Delivery policy | 🌐 Full product URL |

## Why scrape Fyndiq.se?

Fyndiq.se is a popular e-commerce marketplace in Sweden, aggregating millions of products from multiple sellers and focusing on bargain shopping, which makes it a valuable source of comprehensive data for anyone looking to analyze market trends or find competitive products.

Whether you're an e-commerce seller, market researcher, price comparison platform, or simply looking to analyze the Swedish e-commerce market, scraping Fyndiq.se can help you:

- Find products that match your criteria
- Analyze pricing trends and competition
- Monitor stock levels across sellers
- Research merchant offerings and strategies
- Track product ratings and reviews
- Understand delivery options and policies
- Monitor climate compensation initiatives
- Build price comparison tools

## How to use Fyndiq.se Scraper?

Fyndiq.se Scraper is designed for easy and fast start even if you've never extracted data from websites before. Here's how you can extract data from Fyndiq.se with this web scraping tool:

1. Create a free Apify account using your email.
2. Open Fyndiq.se Scraper on the Apify platform.
3. Click on the **Try for free** button.
4. Enter the start URLs for product search pages or individual product pages.
5. Click on the **Start** button and wait for the data to be extracted.
6. Download your data in JSON, XML, CSV, Excel, or HTML.

## Input

The actor accepts the following input parameters:

- `startUrls` (array of objects) - **Required**. URLs to start with. You can provide both search/listing page URLs and individual product detail page URLs.
- `maxItems` (integer) - The maximum number of products to scrape. Default: 5
- `proxyConfiguration` (object) - Proxy configuration settings.

### Supported URL Types

You can use both search pages and individual product detail pages:

**Search/Listing Pages Examples:**

- Search page: `https://fyndiq.se/s/?q=samsung&searchAction=search_in_main`
- Category page: `https://fyndiq.se/c/mobil-surfplattor/`

**Product Detail Pages Examples:**

- Detail page: `https://fyndiq.se/produkt/2-pack-samsung-galaxy-a17-skarmskydd-i-hardat-glas-a08c86c774b045a9/`

Example:

```
{
    "startUrls": [
        { "url": "https://fyndiq.se/s/?q=samsung&searchAction=search_in_main" },
        { "url": "https://fyndiq.se/produkt/2-pack-samsung-galaxy-a17-skarmskydd-i-hardat-glas-a08c86c774b045a9/" }
    ],
    "maxItems": 10,
    "proxyConfiguration": {
        "useApifyProxy": true,
        "apifyProxyGroups": ["RESIDENTIAL"],
        "apifyProxyCountry": "SE"
    }
}
```

### Note: The startUrls field is required

## Output

The scraped data will be saved as a dataset. Each item will represent a product listing. You can choose in what format to download your data: JSON, JSONL, HTML table, CSV, Excel spreadsheet, or NDJSON.

In the output below you'll see a preview of the data for each item in the dataset. Each item in the dataset will look similar to the format below:

```
{
    "url": "https://fyndiq.se/produkt/2-meter-laddare-kompatibelt-med-samsung-iphone-17-pro-max-snabbladdare-usb-c-laddare-kabel-vit-7b1ec4955d7c481b/",
    "title": "2 meter Laddare kompatibelt med Samsung - iPhone 17 pro Max- Snabbladdare - USB-C Laddare - Kabel Vit",
    "sku": "2m_usbc_white",
    "productId": "a14f795aa9c39b8a9981f5004e1c1b17",
    "brand": "Mfour",
    "price": "75 kr",
    "ratingCount": 41,
    "averageRating": 4.2,
    "stock": 135,
    "status": "for sale",
    "deliveryType": "",
    "deliveryMin": "2026-02-05",
    "deliveryMax": "2026-02-09",
    "description": "2 meter lång snabbladdare för Samsung<br><br>USB-C till USB-C laddningskabel för mobiltelefoner och andra enheter...",
    "merchantName": "Mfour",
    "breadCrumbs": ["Mobil & Surfplattor", "Laddare", "USB-C"],
    "images": [
        "https://cdn.quickbutik.com/images/7942d/products/6849deea032f5.png?auto=format",
        "https://quickbutik.imgix.net/7942d/products/65aec699960ad.jpeg?auto=format"
    ],
    "climateCompensationText": "Vi kompenserar för det klimatavtryck som våra produkter orsakar vid tillverkningen och transporten...",
    "deliveryPolicyText": "Fyndiq har inget eget lager utan arbetar med enskilda butiker som lagerhåller produkter..."
}
```

### Notes and Limitations

- The actor relies on the structure of the Fyndiq.se website. If the website structure changes, the actor may need to be updated
- Ensure you comply with the terms of service of fyndiq.se when using this actor.
- For large-scale scraping, use Apify's proxy services to avoid IP blocking.

### 🔍 Looking to Scrape more E-commerce Websites?

In addition to this actor, you can explore our suite of dedicated scrapers tailored for other popular e-commerce and marketplace platforms. Each scraper is optimized for its target site to ensure accurate, efficient, and high-performance data extraction.

| Scraper | Country | Description |
| --- | --- | --- |
| [Coolblue.nl Scraper](https://apify.com/lexis-solutions/coolblue-scraper) | Netherlands | Scrape Coolblue category, search and product pages at scale to extract product titles, prices, descriptions, specs, images, stock, ratings and reviews for pricing, inventory and market analysis. |
| [Sklepopon Scraper](https://apify.com/lexis-solutions/sklepopon-scraper) | Poland | SklepOpon (sklepopon.com) is a Polish e-commerce site specializing in tyres (car, motorcycle, off-road) offering a searchable catalogue by size, season and other filters, with pricing and delivery information (advertises free delivery). The page appears to be a retail storefront (SklepOpon.com) where users can search and buy tyres and view product detail pages, availability and promotions. |
| [Komplett Scraper](https://apify.com/lexis-solutions/komplett-scraper) | Norway | Scrape Komplett.se, Komplett.no, Komplett.dk, and Komplett.fi for detailed product data, including prices, stock, images, and full specifications from search, category, and product pages, ideal for Nordic e-commerce analysis. |

Explore these solutions to expand your data collection capabilities across e-commerce websites.

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:info@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

Image Credit: [https://fyndiq.se/](https://fyndiq.se/)