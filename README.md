# 📊 Market Intelligence Agent

An automated AI-powered product price comparison system built with **n8n**, **Google Gemini**, and **Telegram Bot API**.

Market Intelligence Agent receives product search requests through Telegram, understands user intent using an AI agent, retrieves product information from multiple Iranian marketplaces, normalizes the collected data, and generates structured price comparison reports.

<img width="1357" height="431" alt="image" src="https://github.com/user-attachments/assets/4ba27a1f-6387-40c4-9fe4-f231870bcf92" />


Test:
<img width="569" height="543" alt="image" src="https://github.com/user-attachments/assets/8b927dd1-7528-470d-9605-5cb1bdc321e7" />


## 🚀 Features

- **AI-Powered Request Analysis:** Uses Google Gemini to understand Persian and English user messages.
- **Multi-Product Search:** Supports searching for multiple products in a single request.
- **Multi-Source Price Comparison:** Collects product information from four Iranian marketplaces:
  - [Digikala](https://www.digikala.com/)
  - [Torob](https://torob.com/)
  - [Divar](https://divar.ir/)
  - [Sheypoor](https://www.sheypoor.com/)
- **Smart Source Selection:** Only searches platforms explicitly selected by the user.
- **Intent Classification:** Distinguishes between general conversations and product price search requests.
- **Data Normalization:** Converts different marketplace response structures into a unified data format.
- **Price Analysis:** Calculates:
  - Minimum price
  - Maximum price
  - Average price
  - Price difference
  - Percentage difference
- **Cheapest Offer Detection:** Identifies the cheapest available offer.
- **Telegram Integration:** Delivers formatted comparison reports directly to users.
- **Message Splitting:** Divides long reports into multiple Telegram messages to handle Telegram message length limitations.

## 🏗️ Architecture

The workflow consists of several interconnected processing stages:

```text
                  Telegram User
                        |
                        v
                 Telegram Trigger
                        |
                        v
                   If (/start)
                        |
            +-----------+-----------+
            |                       |
           Yes                      No
            |                       |
            v                       v
       Welcome Message         Edit Fields
                                    |
                                    v
                               AI Agent
                                    |
                                    v
                              Classify
                                    |
                                    v
                                IF Node
                                    |
                  +-----------------+----------------+
                  |                                  |
             Price Search                       General Chat
                  |                                  |
                  v                                  v
                Switch                         Basic LLM Chain
                  |                                  |
       +----------+----------+                       v
       |          |          |                  Telegram Reply
       v          v          v
   Digikala     Torob      Divar       Sheypoor
       |          |          |              |
       +----------+----------+--------------+
                         |
                         v
                    Edit Fields
                         |
                         v
               Data Normalizer
                         |
                         v
             Price Comparator &
              Response Generator
                         |
                         v
                  Telegram Reply
```

## 🧠 AI Request Analysis

The Request Analysis Agent uses Google Gemini to extract structured information from user messages.

It identifies:

- Requested products
- Explicitly selected marketplaces
- User intent
- Whether product classification and price searching should proceed
- Whether clarification is required

Example:

**User Request:**

```text
قیمت گوشی سامسونگ A15 رو در ترب و دیجی‌کالا پیدا کن
```

**Expected AI Output:**

```json
{
  "intent": "price_search",
  "products": ["گوشی سامسونگ A15"],
  "sources": ["torob", "digikala"],
  "need_classify": true,
  "needs_clarification": false,
  "clarification_question": null
}
```

The system does not automatically select marketplaces that the user has not explicitly requested.

## 🔄 Data Processing Pipeline

### 1. Data Collection

HTTP Request nodes retrieve product information from the selected marketplaces.

### 2. Data Normalization

The Code Node Data Normalizer extracts common product attributes and converts different API response structures into a unified format.

Normalized product fields include:

| Field | Description |
|---|---|
| source | Marketplace identifier |
| product_name | Product name |
| price | Product price |
| currency | Currency identifier |
| seller | Seller information |
| url | Product URL |
| condition | Product condition |
| location | Product location |
| collected_at | Data collection timestamp |

### 3. Price Comparison

The Price Comparator & Response Generator processes normalized products and groups similar products using normalized product names and currency.

It calculates price statistics and identifies the cheapest available offer.

### 4. Report Generation

The final report is generated in Persian and includes:

- Number of valid products
- Number of marketplaces
- Product comparison results
- Minimum and maximum prices
- Average price
- Price differences
- Cheapest seller and marketplace
- Product links
- Collection timestamp

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini 3.1 Flash Lite | AI request analysis |
| Google Gemini 2.5 Flash | General conversation |
| JavaScript | Data processing and comparison |
| Telegram Bot API | User interaction |
| HTTP Request | Marketplace data retrieval |

## ⚙️ Installation & Setup

### Prerequisites

- A running n8n instance
- A Telegram Bot Token
- Google Gemini API Key
- Required marketplace API access

### Setup

1. Clone or download this repository.
2. Open your n8n instance.
3. Import the workflow JSON file.
4. Configure Telegram credentials.
5. Configure Google Gemini credentials.
6. Configure marketplace API access.
7. Add the required API key for Divar.
8. Review HTTP Request configurations and activate the workflow.

### Import Workflow

In n8n:

1. Open the Workflows dashboard.
2. Select **Import from File**.
3. Choose the workflow JSON file.
4. Configure credentials.
5. Test the workflow before activation.

## 📁 Project Structure

```text
Market-Intelligence-Agent/
│
├── workflow/
│   └── market-intelligence-agent.json
│
├── README.md
│
└── LICENSE
```

## ⚠️ Limitations & Notes

- Marketplace API availability and response structures may change.
- Divar requires a valid API key.
- Sheypoor integration depends on the configured third-party API.
- Product extraction depends on the response structure returned by each marketplace.
- Price information may not always be available or accurate.
- The system currently uses product-name normalization for grouping similar products; it does not guarantee semantic equivalence between different product variants.
- Telegram message length limitations are handled by splitting long reports into smaller messages.
- This workflow is currently configured for Persian-language price comparison reports.

## 🔮 Future Improvements

- Add more Iranian and international marketplaces.
- Improve product matching using AI embeddings.
- Add historical price tracking.
- Build a price trend analysis dashboard.
- Introduce scheduled price monitoring.
- Add product availability notifications.
- Implement more robust marketplace-specific extraction adapters.
- Improve error handling and API failure recovery.

## 👨‍💻 Author

**Amir Mohammad Nashalji**

- GitHub: [@Amirmoh11n](https://github.com/Amirmoh11n)
- LinkedIn: [Amir Mohammad Nashalji](https://www.linkedin.com/in/amirmohammad-nashalji-6b7aa741)

---

<p align="center">
  Built with n8n, JavaScript, Google Gemini and Telegram.
</p>
