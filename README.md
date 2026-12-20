# 🛒 Product Price Drop Alert Automation using n8n

An automated product price monitoring and notification system built using **n8n, HTTP Request, JavaScript, and Email Notifications**.

This workflow automatically checks product prices at scheduled intervals, compares the current price with a predefined target price, and sends an alert when the product price drops below the expected threshold.

## 📌 Project Overview

Online product prices change frequently, and manually checking them can be time-consuming.

This project automates price monitoring using n8n. It periodically fetches product information through an API, analyzes the current price, compares it with a predefined target price, and sends an email notification when the price drops below the specified threshold.

The workflow also records price information for tracking and analysis.

## ✨ Features

- 🛍️ **Product Price Monitoring** – Automatically checks product prices.
- ⏰ **Scheduled Execution** – Runs at predefined intervals.
- 🌐 **API Integration** – Fetches product information using HTTP Request.
- 📉 **Price Comparison** – Compares current prices against target prices.
- 🚨 **Price Drop Alerts** – Sends email notifications when prices decrease below the target.
- 📊 **Price Tracking** – Records product prices and timestamps.
- 🔄 **Automated Processing** – Eliminates repetitive manual price checking.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Schedule Trigger | Scheduled price monitoring |
| HTTP Request | Fetch product information |
| JavaScript | Price analysis and comparison |
| IF Node | Price drop condition |
| Email / Gmail | Price alert notifications |
| Google Sheets | Price history tracking |
| JSON | API response handling |

## 🔄 Workflow Architecture

The automation follows these steps:

1. **Schedule Trigger** – Executes the workflow at scheduled intervals.
2. **Product Configuration** – Stores the product name, product ID, and target price.
3. **HTTP Request** – Fetches the latest product information from an API.
4. **Price Analysis** – Extracts and validates the current product price.
5. **Price Comparison** – Compares the current price with the target price.
6. **IF Node** – Checks whether the current price is below the target price.
7. **Email Notification** – Sends an alert when the price drops below the target.
8. **Google Sheets** – Optionally logs the current price and timestamp.

## 📥 Example Product Configuration

```json
{
  "productId": 1,
  "productName": "Wireless Headphones",
  "threshold": 100
}
```

## 📊 Example Price Comparison

| Product | Current Price | Target Price | Status |
|---|---:|---:|---|
| Wireless Headphones | $85 | $100 | 🔥 Price Drop |
| Smart Watch | $120 | $100 | ⏳ No Alert |
| Bluetooth Speaker | $75 | $90 | 🔥 Price Drop |

## 💻 JavaScript Price Analysis

The Code Node processes the API response and compares the current price with the configured target price.

```javascript
const api = $json;

// Get original product configuration
const product = $('Product Configuration').item.json;

// Extract API price
const price = Number(api.price);

// Get threshold
const threshold = Number(product.threshold);

if (Number.isNaN(price)) {
  throw new Error('Product price is missing');
}

if (Number.isNaN(threshold)) {
  throw new Error('Threshold price is missing');
}

return {
  json: {
    productName: api.title || product.productName,
    currentPrice: price,
    threshold: threshold,
    priceStatus: price < threshold
      ? 'Price Drop'
      : 'No Price Drop'
  }
};
```

## 📧 Example Email Notification

**Subject:** 🚨 Price Drop Alert – Wireless Headphones

Good news!

The price of your tracked product has dropped below your target price.

- Product: Wireless Headphones
- Current Price: $85
- Target Price: $100
- Status: Price Drop Detected

It's a good time to check the product!

## ⚙️ Requirements

Before running this project, make sure you have:

- An n8n instance (self-hosted or cloud).
- Access to a product API.
- Product ID and target price.
- Email credentials configured in n8n.
- Basic knowledge of HTTP requests and JSON.

## 🚀 Installation & Setup

### Step 1: Create an n8n Workflow

1. Open your n8n instance.
2. Create a new workflow.
3. Add a Schedule Trigger node.
4. Configure the execution interval (for example, every 6 hours).

### Step 2: Configure Product Details

Add a Set or Edit Fields node named `Product Configuration`.

Create these fields:

- `productId`
- `productName`
- `threshold`

### Step 3: Configure HTTP Request

1. Add an HTTP Request node.
2. Set the HTTP method to `GET`.
3. Configure your product API endpoint.
4. Pass the product ID dynamically.
5. Execute the node to retrieve product information.

### Step 4: Configure Price Analysis

1. Add a Code node.
2. Select Run Once for Each Item.
3. Add the JavaScript price analysis code.
4. Validate the current price and target price.

### Step 5: Configure IF Node

Add an IF node to check:

```text
currentPrice < threshold
```

- **True:** Send a price drop notification.
- **False:** Continue monitoring without sending an alert.

### Step 6: Configure Email Notifications

1. Add an Email Send or Gmail node.
2. Connect your email credentials.
3. Configure the recipient email address.
4. Add product name, current price, and target price to the email.

### Step 7: Test and Activate

1. Execute the workflow manually.
2. Test with different product prices.
3. Verify the price comparison.
4. Confirm that email alerts are delivered.
5. Activate the workflow for scheduled monitoring.

## 📂 Project Structure

```text
Product-Price-Drop-Alert/
│
├── README.md
├── price-drop-workflow.json
│
└── screenshots/
    ├── workflow.png
    ├── price-analysis.png
    └── price-alert-email.png
```

## 🎯 Use Cases

- E-commerce price monitoring.
- Online shopping deals.
- Electronics price tracking.
- Product discount notifications.
- Competitor price monitoring.
- Automated shopping alerts.

## 📈 Future Improvements

- Add Telegram notifications.
- Monitor multiple products simultaneously.
- Track historical prices using Google Sheets.
- Generate price trend reports.
- Integrate AI-powered deal analysis.
- Add product URL tracking.
- Send alerts only once per price drop to prevent repeated notifications.

## 👨‍💻 Author

Created as a hands-on **n8n Workflow Automation Project**.

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ on GitHub!

---

**Built with ❤️ using n8n Automation.**
