![SharpAPI GitHub cover](https://sharpapi.com/sharpapi-github-laravel-bg.jpg "SharpAPI PHP Client")

# Ecommerce Product Review Sentiment API for PHP

## 🛒 Analyze product review sentiment using AI - returns POSITIVE/NEGATIVE/NEUTRAL

[![Latest Version on Packagist](https://img.shields.io/packagist/v/sharpapi/php-ecommerce-product-review-sentiment.svg?style=flat-square)](https://packagist.org/packages/sharpapi/php-ecommerce-product-review-sentiment)
[![Total Downloads](https://img.shields.io/packagist/dt/sharpapi/php-ecommerce-product-review-sentiment.svg?style=flat-square)](https://packagist.org/packages/sharpapi/php-ecommerce-product-review-sentiment)

Check the full documentation on the [Ecommerce Product Review Sentiment API for PHP API](https://sharpapi.com/en/catalog/ai/e-commerce/product-review-sentiment-checker) page.

---

## Quick Links

| Resource | Link |
|----------|------|
| **Main API Documentation** | [Authorization, Webhooks, Polling & More](https://documenter.getpostman.com/view/31106842/2s9Ye8faUp) |
| **Postman Documentation** | [View Docs](https://documenter.getpostman.com/view/31106842/2sBXVeGsa8) |
| **Product Details** | [SharpAPI.com](https://sharpapi.com/en/catalog/ai/e-commerce/product-review-sentiment-checker) |
| **SDK Libraries** | [GitHub - SharpAPI SDKs](https://github.com/sharpapi) |

---

## Requirements

- PHP >= 8.0

---

## Installation

### Step 1. Install the package via Composer:

```bash
composer require sharpapi/php-ecommerce-product-review-sentiment
```

### Step 2. Visit [SharpAPI](https://sharpapi.com/) to get your API key.

---
## Laravel Integration

Building a Laravel application? Check the Laravel package version for better integration.

---

## What it does

Analyze product review sentiment using AI - returns POSITIVE/NEGATIVE/NEUTRAL

---

## Usage
```php
<?php

require __DIR__ . '/vendor/autoload.php';

use SharpAPI\EcommerceReviewSentiment\ProductReviewSentimentClient;
use GuzzleHttp\Exception\GuzzleException;

$apiKey = 'your_api_key_here';
$client = new ProductReviewSentimentClient(apiKey: $apiKey);

try {
    $statusUrl = $client->analyzeReviewSentiment(
        content: 'Your text content here',
        language: 'English'
    );

    // Optional: Configure polling
    $client->setApiJobStatusPollingInterval(10);
    $client->setApiJobStatusPollingWait(180);

    // Fetch results (polls automatically)
    $result = $client->fetchResults($statusUrl);
    $resultData = $result->getResultJson();

    echo $resultData;
} catch (GuzzleException $e) {
    echo "API error: " . $e->getMessage();
}
```

---

## Example Response
```json

{
    "data": {
        "type": "api_job_result",
        "id": "7f829234-0e87-4796-a820-4f9fe5de5aab",
        "attributes": {
            "status": "success",
            "type": "ecommerce_review_sentiment",
            "result": {
                "score": "85",
                "opinion": "NEGATIVE"
            }
        }
    }
}

```
---

## Links

Learn more about the [Product Review Sentiment Checker API](https://sharpapi.com/en/catalog/ai/e-commerce/product-review-sentiment-checker) on SharpAPI.com.

Related APIs on SharpAPI.com:

- [Product Categorization API](https://sharpapi.com/en/catalog/ai/e-commerce/product-categorization)
- [Product Description Generator API](https://sharpapi.com/en/catalog/ai/e-commerce/product-description-generator)
- [Spam Detector API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/spam-detector)

SharpAPI is a product of [A2Z WEB PTE. LTD.](https://a2zweb.co/).

---

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

---

## Credits

- [A2Z WEB LTD](https://github.com/a2zwebltd)
- [Dawid Makowski](https://github.com/makowskid)
- Boost your [PHP AI](https://sharpapi.com/) capabilities!

---

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.

---

## Social Media

🚀 For the latest news, tutorials, and case studies, don't forget to follow us on:
- [SharpAPI X (formerly Twitter)](https://x.com/SharpAPI)
- [SharpAPI YouTube](https://www.youtube.com/@SharpAPI)
- [SharpAPI Vimeo](https://vimeo.com/SharpAPI)
- [SharpAPI LinkedIn](https://www.linkedin.com/products/a2z-web-ltd-sharpapicom-automate-with-aipowered-api/)
- [SharpAPI Facebook](https://www.facebook.com/profile.php?id=61554115896974)
