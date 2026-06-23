[Goat Product Search Scraper](https://apify.com/ecomscrape/goat-product-search-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# GOAT.com Product Search Scraper

The sneaker resale market has exploded into a multi-billion dollar industry, with GOAT hitting $2 billion in gross merchandise value (GMV) over the last 12 months. As the global platform for the greatest products from the past, present and future, GOAT.com stands as the premier authenticated marketplace for sneakers, apparel, and accessories. For businesses, researchers, and developers looking to access this valuable product data, manual collection is time-consuming and inefficient. Our GOAT.com Product Search Scraper solves this challenge by automating data extraction from this authenticated marketplace.

## Why Scrape GOAT.com?

GOAT not only acts as a marketplace between buyers and sellers, but also verifies the authenticity of sneakers (to combat the many fake and counterfeits in the sneaker resale market). This makes GOAT's data uniquely valuable - every product listed has been verified for authenticity using proprietary AI technology. The platform features new releases, iconic styles and exclusive collaborations from Nike and Air Jordan to adidas and New Balance, making it an essential data source for:

- Market researchers analyzing sneaker trends and pricing
- Retailers monitoring competitor pricing and inventory
- Investment analysts tracking luxury goods markets
- E-commerce platforms seeking authentic product data
- Brand managers monitoring resale market performance

## GOAT.com Scraper Overview

Our scraper efficiently extracts comprehensive product information from GOAT's authenticated marketplace. Built with advanced proxy rotation and retry mechanisms, it ensures reliable data collection while respecting the platform's infrastructure. The scraper handles dynamic content loading and provides structured output suitable for immediate analysis or database integration.

**Key Features:**

- Automatic retry handling for reliable data extraction
- Residential proxy support to avoid detection
- Country-specific proxy selection for localized data
- Configurable item limits per URL
- Structured JSON output with essential product fields

**Target Users:**

- Market research companies analyzing sneaker trends
- E-commerce businesses monitoring pricing strategies
- Data analysts studying luxury goods markets
- Developers building sneaker-focused applications

## Input Configuration

Example url 1: [https://www.goat.com/search?query=Jordan%204](https://www.goat.com/search?query=Jordan%204)

Example url 2: [https://www.goat.com/search?query=t-shirt](https://www.goat.com/search?query=t-shirt)

Example url 3: [https://www.goat.com/apparel/outerwear](https://www.goat.com/apparel/outerwear)

Example Screenshot of product information page:

![](https://images.apifyusercontent.com/V5xydH44PgDgIYewELkOaSeXj7-QMVcqwU-v_DEEMM0/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby8yY0xYNnFrL1NjcmVlbnNob3QtZnJvbS0yMDI1LTAxLTEwLTE1LTExLTQ4LnBuZw.webp)

### Input Format

The scraper accepts configuration through a JSON object with several key parameters:

#### Scrape with URLs:

```
{
  "max_retries_per_url": 2, // Maximum number of retry attempts for each URL
  "proxy": { // Proxy configuration to avoid bot detection
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "US" // Choose a country that matches your target data location
  },
  "max_items_per_url": 20, // Total number of items you want to scrape
  "urls": [ // Product list page URLs to scrape
    "https://www.goat.com/sneakers",
    "https://www.goat.com/search?query=Jordan%204",
    "https://www.goat.com/apparel/outerwear"
  ],
  "ignore_url_failures": true // Continue scraping even if some URLs fail
}
```

**The `urls` parameter**: List of product list page URLs that you want to scrape. You can add URLs one by one, or use the Bulk edit section to add a prepared list.

**The `ignore_url_failures` parameter**: If set to `true`, the scraper will continue running even if some URLs fail to be scraped after reaching the maximum number of retries. This ensures that one problematic URL doesn't stop your entire scraping job.

*When you provide a list of URLs for scraping, all options in the "Scrape with search filters" section will be disabled. The system will only collect data from the URLs you specified.*

#### Scrape with Search Filters:

```
{
  "max_retries_per_url": 2, // Maximum number of retry attempts for each search filter
  "proxy": { // Proxy configuration to avoid bot detection
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "US" // Choose a country that matches your target data location
  },
  "max_items_per_url": 20, // Total number of items you want to scrape
  "keyword": "Jordan 4", // Search keyword to find products
  "gender": "men", // Filter by gender/category
  "condition": "new_no_defects", // Filter by item condition
  "sort_by": "price_low_high", // Sort products by specific criteria
  "page": 1 // Starting page number for search results
}
```

**The `keyword` parameter**: The search keyword to find products (e.g., "Jordan 4", "Yeezy", "Nike Dunk", "hoodie").

**The `gender` parameter**: Filter products by gender/category:

- `"men"` - Men's items
- `"women"` - Women's items
- `"youth"` - Youth items
- `"infant"` - Infant items

**The `condition` parameter**: Filter products by condition:

- `"new_no_defects"` - New (no defects)
- `"used"` - Used
- `"new_with_defects"` - New with Defects

**The `sort_by` parameter**: Sort products by various criteria:

- `"popular"` - Popular (most popular first)
- `"new_in_apparel"` - New In (Apparel) - latest arrivals
- `"price_low_high"` - Price (low to high)
- `"price_high_low"` - Price (high to low)

**The `page` parameter**: Starting page number for scraping, useful for continuing interrupted scrapes or targeting specific result ranges.

*When using search filters for scraping, you need to leave the `urls` field empty (or set it to `null`) in the "Scrape with URLs" configuration.*

#### General Options:

**The `max_items_per_url` parameter**: Limits the number of products extracted from each product list page or search results page. The default value is 20, providing a manageable batch size while allowing for comprehensive data collection.

**The `max_retries_per_url` parameter**: Sets the maximum number of retry attempts for each URL or search filters if the scrape is detected as a bot or the page fails to load. The default value is 2, providing a good balance between thoroughness and efficiency.

**The `proxy` parameter**: Proxy configuration is essential for maintaining anonymity and avoiding detection. The residential proxy option ensures that your scraping activities appear as legitimate browsing, reducing the risk of being blocked or rate-limited. You should choose a country that matches the location of the website you're scraping (e.g., US for goat.com).

**Output:**

The scraper returns structured data with six essential fields for each extracted product:

```
[ // List of product information
  {
    "id": "1253639",
    "url": "https://www.goat.com/sneakers/air-jordan-4-retro-military-blue-2024-fv5029-141",
    "title": "Air Jordan 4 Retro 'Military Blue' 2024",
    "release_date": "Air Jordan 4 Retro 'Military Blue' 2024\n2024",
    "price": 140.0,
    "currency": "$",
    "image_url": "https://image.goat.com/transform/v1/attachments/product_template_pictures/images/099/440/967/original/1253639_00.png.png?action=crop&width=750",
    "from_url": "https://www.goat.com/search?query=Jordan%204"
  }, // ... Many other product details
]
```

**Output Fields Explained:**

- **Id**: GOAT's unique product identifier, typically corresponding to the style code. Essential for tracking specific products across different listings and variations.
- **Url**: Direct link to the product page on GOAT. Useful for deep-linking, verification, and accessing additional product details.
- **Title**: Complete product name including brand, model, colorway, and year. Critical for product identification and catalog matching.
- **Release Date**: Original release date in YYYY-MM-DD format. Valuable for analyzing product age, investment potential, and historical pricing trends.
- **Price**: Current market price in cents (multiply by 100). GOAT displays the lowest available price, making this field crucial for pricing analysis.
- **Currency**: Price currency code (USD, EUR, etc.). Important for international market analysis and currency conversion.
- **Image Url**: High-resolution product image link. Essential for visual product catalogs, authentication verification, and marketing materials.

## Usage Instructions

**Step 1: Choose Your Scraping Approach**

**Option A - URL-Based Configuration:**

Navigate to GOAT.com and use the website's navigation and search features to find the products you need. Input GOAT product list page URLs or search result pages. Copy the complete URLs ensuring they are properly formatted and accessible.

**Option B - Filter-Based Configuration:**

Define your search parameters using the built-in filters:

- Set `keyword` for specific products (e.g., "Jordan 4", "Yeezy 350", "Nike Dunk")
- Select `gender` to target specific categories (men, women, youth, infant)
- Choose `condition` to filter by item state (new, used, new with defects)
- Select `sort_by` to organize results (popular, new arrivals, price sorting)
- Set `page` to start from a specific results page

**Step 2: Set Proxy Configuration**

Use residential proxies with US country selection for best results and reduced blocking. GOAT.com is primarily US-based, so US proxies provide optimal performance.

**Step 3: Configure Additional Parameters**

Set your desired retry limits (`max_retries_per_url`), item limits (`max_items_per_url`), and enable `ignore_url_failures` to ensure robust scraping.

**Step 4: Run Extraction**

Execute the scraper and monitor progress through the provided logging system.

**Step 5: Process Output**

The structured JSON output can be directly imported into databases, spreadsheets, or analysis tools for further analysis.

**Best Practices:**

**Method Selection:**

- Use URL-based scraping for specific product categories or complex search queries with multiple filters
- Use filter-based scraping for keyword searches with standard filtering options
- Combine both approaches: use filters for product discovery, then URLs for targeted collection

**Scraping Strategy:**

- Limit concurrent requests to avoid overwhelming GOAT's servers
- Use US residential proxies to maintain access reliability
- Monitor extraction logs for any blocked requests
- Implement delays between batches for sustainable scraping
- Regularly update your URL list or search keywords to capture new releases

**Filter Optimization:**

- **Gender/Category Strategy**: Target specific demographics by filtering by `gender` (men, women, youth, infant)
- **Condition Analysis**: Use `condition` filters to analyze pricing differences between new and used items
- **Sorting Strategy**:

- Use `"popular"` to identify trending products
- Use `"new_in_apparel"` to track latest releases
- Use `"price_low_high"` for budget-conscious research or finding deals
- Use `"price_high_low"` to identify premium or rare items

**Advanced Filter Combinations:**

- Budget finds: `keyword: "Nike", condition: "used", sort_by: "price_low_high"`
- Latest releases: `keyword: "Jordan", condition: "new_no_defects", sort_by: "new_in_apparel"`
- Premium items: `gender: "men", condition: "new_no_defects", sort_by: "price_high_low"`
- Youth market: `keyword: "sneakers", gender: "youth", sort_by: "popular"`

**Common Use Cases:**

- **Market Research**: Use filter combinations to analyze pricing trends across different conditions and categories
- **New Release Tracking**: Use `sort_by: "new_in_apparel"` with specific `keyword` to monitor latest drops
- **Price Comparison**: Compare prices across different `condition` filters for the same product
- **Demographic Analysis**: Use `gender` filters to segment product data by target audience

**Troubleshooting:**

**Empty Results:**

- For filter-based: Verify keyword spelling and try broader terms
- Test different `gender` or `condition` combinations
- Ensure the product category exists on GOAT

**Access Issues:**

- Verify you're using US residential proxies
- Enable `ignore_url_failures` to continue despite some failures
- Adjust retry limits if experiencing frequent timeouts

**Data Quality:**

- Validate extracted data for completeness, especially pricing and size availability
- For filter-based searches, confirm results match your search criteria
- Monitor for changes in GOAT's website structure that might affect extraction

## Business Applications and Benefits

Our GOAT.com scraper delivers significant time savings and competitive advantages. Manual data collection from GOAT can take hours per hundred products, while automated extraction completes the same task in minutes. The authenticated nature of GOAT's marketplace means you're accessing verified, high-quality product data that's immediately actionable.

**Key Benefits:**

- **Market Intelligence**: Track pricing trends and identify investment opportunities in authenticated sneakers
- **Competitive Analysis**: Monitor competitor inventory levels and pricing strategies
- **Product Catalogs**: Build comprehensive databases of authenticated products with verified details
- **Investment Research**: Analyze historical pricing data to identify appreciating assets
- **Brand Monitoring**: Track how specific brands perform in the resale market

## Conclusion

The GOAT.com Product Search Scraper transforms manual data collection into an automated, efficient process. By extracting authenticated product data from the leading sneaker marketplace, you gain access to verified information that drives informed business decisions. Whether you're conducting market research, monitoring competitor pricing, or building product catalogs, this tool delivers the reliable data you need.

Ready to automate your GOAT.com data collection? Start extracting authenticated sneaker marketplace data today and gain the competitive edge that comes from actionable market intelligence.

# Related Actors

- [**Goat.com Product Details Page Scraper**](https://apify.com/ecomscrape/goat-product-page-details-scraper): A streamlined automation tool that extracts product data from product details page in Goat.com and converts it into structured JSON format.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Goat.com Product Search Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.