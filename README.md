[Aursonline Search Parser Spider](https://apify.com/getdataforme/aursonline-search-parser-spider?fpr=data)

The Aursonline Search Parser Spider is a powerful tool designed to extract detailed product information from the Aursonline platform. This Actor allows users to perform keyword-based searches and retrieve structured data, making it ideal for market research, price monitoring, and competitive analysis.

## Features

- **Keyword-Based Search**: Extracts data based on user-defined keywords.
- **Comprehensive Product Details**: Retrieves information such as title, brand, price, availability, and more.
- **High Data Quality**: Ensures accurate and up-to-date information.
- **Efficient Performance**: Optimized for fast data extraction.
- **User-Friendly Configuration**: Easy setup with minimal input requirements.
- **Scalable**: Handles large volumes of data efficiently.
- **Reliable Output**: Consistent data structure for seamless integration.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Keywords | Array | No | The keywords for the spider to search. | ["water can"] |

## Example Usage

### Example Input

```
{
  "Keywords": ["water can"]
}
```

### Example Output

```
[
  {
    "id": "7056277",
    "title": "RS PRO 10L Green Watering Can",
    "brand": "RS PRO",
    "price": "10.82",
    "display_price": "$10.82",
    "availability": "IN_STOCK",
    "product_url": "https://au.rs-online.com/web/p/watering-cans/7056277",
    "image": "https://media.rs-online.com/t_large/R7056277-01.tif",
    "category": "Watering Cans",
    "specifications": {
      "Brand": "RS PRO"
    },
    "stock_status": "LAST_STOCK_BEING_REMOVED",
    "actor_id": "jE5N1SWIprEqn5o2z",
    "run_id": "2aoQHLCcLa7ImQ6xK"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather insights on product trends and consumer preferences.
- **Competitive Intelligence**: Monitor competitor pricing and product availability.
- **Price Monitoring**: Track price changes over time for specific products.
- **Content Aggregation**: Compile product information for websites or applications.
- **Academic Research**: Analyze market data for research projects.
- **Business Automation**: Automate data collection for business intelligence tools.

## Installation and Usage

1. Search for "Aursonline Search Parser Spider" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is a JSON array where each object contains detailed product information. Key fields include:

- `id`: Unique product identifier.
- `title`: Product title.
- `brand`: Brand name.
- `price`: Product price.
- `availability`: Stock status.
- `product_url`: URL to the product page.
- `image`: URL to the product image.
- `category`: Product category.
- `specifications`: Additional product specifications.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!