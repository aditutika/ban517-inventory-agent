# Inventory Analytics Agent

**Aditya Tutika · BAN 517 Supply Chain Analytics · UNC Wilmington**

A Python and Streamlit app that helps inventory planners decide which items to monitor closely, how much to order, and when to reorder. Users can upload a sales file, enter values directly into five calculators, or ask a question in plain English.

**Key finding:** In the [sample portfolio](ProjectDataV2_UTF8.csv), 22 of 205 items accounted for **66.78% of sales**. A planner could start by reviewing stockout risk for these 22 items, which represent just 10.73% of the catalog.

## Portfolio analysis

Open **CSV Multicriteria Stratification** and select **Load Default** to reproduce these results. The app also displays the five highest-selling items in each class and lets you download the full classification as a CSV.

| Priority class | Items | Sales | Share of sales |
|:---|---:|---:|---:|
| A | 22 | $54,788,937 | 66.78% |
| B | 18 | $10,450,897 | 12.74% |
| C | 22 | $7,829,074 | 9.54% |
| D | 143 | $8,977,242 | 10.94% |
| **Total** | **205** | **$82,046,150** | **100%** |

### How the app assigns priority

Sales measure dollar volume. Point-of-sale hits measure transaction frequency. Weighting both gives frequently purchased items a way to rank higher even when their dollar sales are modest.

1. Rank items separately by sales and hits, highest first. Break ties by ascending item number.
2. For each ranking, calculate the cumulative share through the current item. Assign A through 60%, B above 60% through 80%, C above 80% through 90%, and D above 90%.
3. Convert A, B, C, and D to 4, 3, 2, and 1 points respectively. Match the rankings by item number and calculate **0.65 × sales points + 0.35 × hits points**.
4. Assign the final class using the minimum scores of 3.25 for A, 2.50 for B, and 1.75 for C. Scores below 1.75 fall into D.

For example, an item rated A for sales and C for hits earns **3.30 points**, placing it in class A. Because the final class combines two scores, class A can represent more than 60% of total sales.

To analyze your own data, upload a CSV with one row per item, unique item numbers, and numeric sales and hits. Use the sample file's column names.

```csv
Item Number,Item Name,UoM,Sales ($),Hits
1001,USB adapter,EA,12500,310
1002,Monitor,EA,48000,120
1003,Keyboard,EA,18200,215
```

## Inventory decisions

| Planning question | Model | Output |
|---|---|---|
| How much should we order at a time? | Economic order quantity (EOQ) | Order size that balances ordering and holding costs |
| Is a bulk discount worth the extra stock? | Quantity discounts | Lowest-cost feasible order size across price breaks |
| When should we reorder? | Continuous review | Safety stock and reorder point |
| How much should we order at the next review? | Fixed-period review | Target inventory and order quantity |
| How many units should we buy for a single selling season? | Newsvendor | Order quantity that balances shortage and surplus costs |

### Try an example

In **Direct Interactive Calculators**, select EOQ and use annual demand of 1,000 units, an ordering cost of $10 per order, and an annual holding cost of $2 per unit. Use a $5 unit cost, a five-day lead time, and 250 working days per year.

**Expected result:** 100 units per order. At that quantity, annual ordering and holding costs are each $100.

You can also ask the **AI Decision Agent** the same question.

> We sell 1,000 units per year. Each order costs $10 to place, and holding one unit costs $2 per year. What is the economic order quantity?

Gemini interprets the question and extracts inputs. The Python calculation engine applies the inventory formulas. A rule-based parser handles supported questions when Gemini is unavailable. Check the interpreted values and time units before acting on a recommendation.

## Run locally

With Git and Python installed, clone the repository and create a virtual environment. Python 3.12 was used to verify the test suite.

```bash
git clone https://github.com/aditutika/ban517-inventory-agent.git
cd ban517-inventory-agent
python -m venv .venv
```

Activate the environment using the command for your shell.

- Windows PowerShell — `.venv\Scripts\Activate.ps1`
- macOS or Linux — `source .venv/bin/activate`

Install the dependencies and start Streamlit.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the local URL printed in the terminal. The calculators and CSV analysis work without an API key.

### Optional Gemini configuration

Create `.streamlit/secrets.toml` in the project directory and add your key locally.

```toml
GEMINI_API_KEY = "replace-with-your-key"
```

Restart Streamlit after adding the file. The app also accepts the `GEMINI_API_KEY` environment variable. Keep real credentials out of version control and avoid including confidential information in questions sent to Gemini.

## Tests and source code

Run the tests from the repository root.

```bash
python -m pytest -q test_inventory_tools.py
```

The [test suite](test_inventory_tools.py) covers the five inventory models, portfolio classification, question parsing, and API configuration checks.

| File | Responsibility |
|---|---|
| [app.py](app.py) | Streamlit interface, CSV uploads, results, and downloads |
| [inventory_agent.py](inventory_agent.py) | Gemini integration, fallback parsing, and model selection |
| [inventory_tools.py](inventory_tools.py) | Inventory calculations and weighted classification |
| [requirements.txt](requirements.txt) | Python 
