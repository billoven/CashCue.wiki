The **CashCue** database provides a foundation for managing financial instruments, real-time/daily market data, and user portfolios, while maintaining flexibility for different brokers and transaction types.

---

## 1. `broker_account`

Represents the **accounts** through which the user interacts with financial markets.
Each account may belong to a different broker or platform.

### Fields

* **id (INT, PK)** → Unique identifier of the broker account.
* **name (VARCHAR 100)** → Descriptive broker name (e.g., “Boursorama PEA”, “Interactive Brokers”).
* **account\_number (VARCHAR 50, UNIQUE)** → Broker’s account reference number.
* **account\_type ** ENUM('PEA','CTO','PER','ASSURANCE_VIE','OTHER') → Type of account (PEA, standard brokerage/CTO, PER, Assurance Vie, or other)
* **currency (CHAR 3)** → Base account currency (default: `EUR`).
* **created\_at (TIMESTAMP)** → Automatic timestamp when the account is created.

### Role

Acts as the **anchor point** for user transactions, dividends, and portfolio snapshots.

---

## 2. `instrument`

Represents a **financial instrument** (stock, ETF, bond, fund, etc.) being tracked or traded.

### Fields

* **id (INT, PK)** → Unique instrument ID.
* **symbol (VARCHAR 20, UNIQUE)** → Trading symbol/ticker (e.g., `AAPL`, `BNP`, `AMUN`).
* **label (VARCHAR 255)** → Human-readable instrument name.
* **isin (VARCHAR 20, UNIQUE)** → International Securities Identification Number (optional, ensures uniqueness).
* **type (ENUM)** → Nature of the instrument (`STOCK`, `ETF`, `BOND`, `FUND`, `OTHER`).
* **currency (CHAR 3)** → Instrument currency (default: `EUR`).
* **created\_at (TIMESTAMP)** → Creation date of the record.

### Role

Central entity referenced by prices, transactions, and dividends.

---

## 3. `realtime_price`

Stores **intraday market quotes** for instruments (granularity: seconds or minutes).

### Fields

* **id (BIGINT, PK)** → Unique identifier.
* **instrument\_id (INT, FK)** → Linked to `instrument`.
* **price (DECIMAL 12,4)** → Market price captured.
* **currency (CHAR 3)** → Currency of the quote.
* **captured\_at (TIMESTAMP)** → Timestamp when the price was recorded.

### Role

Provides a basis for **live monitoring**, alerting, and short-term decision-making.

---

## 4. `daily_price`

Stores **end-of-day market data** (OHLC + volume).

### Fields

* **id (BIGINT, PK)**
* **instrument\_id (INT, FK)** → Linked to `instrument`.
* **date (DATE)** → Trading day.
* **open\_price (DECIMAL 12,4)** → Opening price.
* **high\_price (DECIMAL 12,4)** → Daily high.
* **low\_price (DECIMAL 12,4)** → Daily low.
* **close\_price (DECIMAL 12,4)** → Closing price.
* **volume (BIGINT)** → Number of shares traded.
* **pct\_change (DECIMAL 6,2)** → % change vs previous close.
* **UNIQUE (instrument\_id, date)** → Ensures no duplicate records.

### Role

Supports **historical analysis, backtesting, and trend detection**.

---

## 5. `order_transaction`

Represents executed **buy/sell orders**.

### Fields

* **id (BIGINT, PK)**
* **broker\_id (INT, FK)** → Linked to `broker_account`.
* **instrument\_id (INT, FK)** → Linked to `instrument`.
* **order\_type (ENUM)** → `BUY` or `SELL`.
* **quantity (DECIMAL 12,4)** → Number of shares/contracts.
* **price (DECIMAL 12,4)** → Unit price at execution.
* **fees (DECIMAL 12,4)** → Transaction costs.
* **total\_cost (DECIMAL 14,2, GENERATED)** → `(quantity * price + fees)`.
* **trade\_date (DATE)** → Trade execution date.
* **settled (BOOLEAN)** → Whether the trade has settled.

### Role

Tracks **portfolio composition and cost basis**.

---

## 6. `dividend`

Captures **income events** (dividend or coupon payments).

### Fields

* **id (BIGINT, PK)**
* **broker\_id (INT, FK)** → Linked to `broker_account`.
* **instrument\_id (INT, FK)** → Linked to `instrument`.
* **amount (DECIMAL 12,4)** → Net dividend received (after taxes).
* **gross\_amount (DECIMAL 12,4)** → Optional: gross dividend before taxes.
* **currency (CHAR 3)** → Currency of payment.
* **payment\_date (DATE)** → Date of dividend payment.
* **taxes\_withheld (DECIMAL 12,4)** → Taxes retained.
* **created\_at (TIMESTAMP)** → Record creation.

### Role

Supports **income tracking and tax reporting**.

---

## 7. `portfolio_snapshot`

Daily snapshot of the **portfolio state** at broker level.

### Fields

* **id (BIGINT, PK)**
* **broker\_id (INT, FK)** → Linked to `broker_account`.
* **date (DATE)** → Snapshot date.
* **total\_value (DECIMAL 14,2)** → Market value of the portfolio.
* **invested\_amount (DECIMAL 14,2)** → Total invested capital.
* **unrealized\_pl (DECIMAL 14,2)** → Unrealized profit/loss.
* **realized\_pl (DECIMAL 14,2)** → Realized profit/loss (from closed trades).
* **dividends\_received (DECIMAL 14,2)** → Cumulative dividends.
* **cash\_balance (DECIMAL 14,2)** → Remaining broker account cash.
* **UNIQUE (broker\_id, date)** → Ensures only one snapshot per broker per day.

### Role

Enables **portfolio performance tracking**, reporting, and visualization.

---

# 🔗 Data Flow in CashCue

1. **Instruments** are registered (`instrument`).
2. Market data is collected in **real-time** (`realtime_price`) and **daily** (`daily_price`).
3. Users execute trades, logged in **order\_transaction**.
4. Passive income is tracked via **dividend**.
5. CashCue computes portfolio performance with **portfolio\_snapshot**.

---
