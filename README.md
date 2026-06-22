[Geekpay Ledger Exporter](https://apify.com/landgeek/geekpay-ledger-exporter?fpr=data)

Welcome to the **GeekPay Ledger Exporter**! This tool is your go-to solution for automating the extraction of ledger entries from GeekPay. Say goodbye to manual data collection and hello to streamlined automation! ✨

## What Does This Tool Do?

1. **Fetch Ledger Entries**: Retrieves detailed ledger entries for each loan, including date, event, principal, interest, fees, and principal balance.

## How Does It Work?

This tool uses clever web scraping techniques (thanks to Puppeteer and Cheerio) to interact with GeekPay's interface. It logs in, navigates through your loans, and extracts all the ledger data you need.

## How to Use It?

### Step 1: Input Your Details

Provide the following details as input:

```
{
  "geekpayEmail": "your-email@example.com",
  "geekpayPassword": "your-secure-password"
}
```

### Step 2: Run the Actor

1. Open the [GeekPay Ledger Exporter](https://apify.com/landgeek/geekpay-ledger-exporter).
2. Hit **Save & Start**.
3. Sit back and relax while the tool does its magic! 🪄

### Step 3: Check the Output

- **Ledger Entries**: Detailed ledger entries for each loan will be saved in the dataset.

Example output:

```
[
  {
    "date": "2025-04-10",
    "event": "Service Fees Entry",
    "principal": "-",
    "interest": "-",
    "fees": "$10.00",
    "principalBalance": "$4,080.00",
    "loanNumber": "12345",
    "loanTitle": "My First Loan",
    "updatedAt": "2025-05-01T15:00:00Z"
  }
]
```

## Features

- **Automated Login**: Logs into your GeekPay account securely.
- **Loan Number Extraction**: Scrapes all loan numbers across multiple pages.
- **Ledger Entry Retrieval**: Fetches detailed ledger entries for each loan.
- **Dataset Integration**: Saves all extracted data into an Apify dataset for easy access.

## Why Use This Tool?

- **Save Time**: Automate repetitive tasks and focus on what matters.
- **Secure**: Your credentials are safe and never stored.
- **Flexible**: Integrate with tools like Zapier or Make.com for dynamic workflows. You can also upload directly to Google Drive!

## Notes

- If you're not comfortable providing your GeekPay credentials, you can purchase the source code and host the Actor yourself.
- Make sure to use a secure password and keep your credentials safe.

## Ready to Get Started?

Head over to the [GeekPay Ledger Exporter](https://apify.com/landgeek/geekpay-ledger-exporter) and let the automation begin! 🚀