# AutoSignals — Theoretical Overview

## Introduction
AutoSignals is designed to provide **objective, data-driven analytics** for cryptocurrency signal providers. By automatically collecting, parsing, validating, and tracking the performance of signals shared in Telegram channels, AutoSignals aims to remove marketing noise and deliver a transparent view of how each provider truly performs.

## Account & Access
- Users must **create an account** and **verify their email**.
- Email verification is essential for automation-related features and access control.
- Analytics access may not strictly require verification, but full platform usage does.

## How AutoSignals Works

### 1. [Signal Collection](Services/TelegramBotService.cs)
- AutoSignals continuously monitors selected **Telegram crypto signal groups**.
- Messages in these groups are scanned for potential trading signals.
- **Regular Expressions (REGEX)** are used to identify and parse:
  - Trading pair / symbol (e.g., BTCUSDT)
  - Direction (**Long** or **Short**)
  - Entry price
  - Stop Loss (SL)
  - Take Profit (TP) targets

### 2. [Signal Validation & Storage](https://github.com/Jacquesvdberg92/AutoSignals-Analytics-and-Automation/tree/main/Services/TG%20Parsers)
- When a valid signal is detected, it is inserted into a dedicated **Signals** table.
- Parsing ensures only messages that fit the required format or content thresholds are considered valid.

### 3. [Signal Activation Logic ](Services/SignalPerformanceService.cs)
- A background service runs periodically and checks the **current asset price** against each signal’s **entry price**.
- When the current price is within **±0.5%** of the specified entry zone:
  - The signal is considered **activated**.
  - A new record is created in the **SignalPerformance** table.
- If a signal is **not activated within 24 hours**, it is automatically **canceled**.

### 4. [Performance Tracking ](Services/SignalPerformanceService.cs)
- Once activated, AutoSignals continues to monitor the price relative to:
  - Entry values
  - Stop Loss
  - All TP targets
- Each performance event (TP hit, SL hit, partials, etc.) is recorded into the **SignalPerformance** table.
- This allows detailed analytics and helps capture the full lifecycle of each signal.

### 5. Price Source & Accuracy Considerations
- Signal performance is tracked using the [**average price across all supported exchanges**](Services/AveragePriceService.cs).
- Small deviations from provider-reported results are expected due to:
  - Exchange price differences
  - Latency in updates
  - Aggregated price methodology

## Analytics & Goals
The ultimate purpose of AutoSignals is to provide **unbiased and transparent performance analytics** for crypto signal providers. Key benefits include:

- Identify true strengths and weaknesses of providers:
  - Better at **Longs** or **Shorts**
  - More effective in **higher timeframes** or **scalping setups**
  - Historical accuracy and risk profile
- Give users confidence by exposing real performance rather than marketing claims.
- Enable users to choose providers that match their personal trading goals.

## Summary
AutoSignals automates the full lifecycle of crypto signal evaluation—from collection to performance tracking—using objective data and standardized logic. By monitoring price action and tracking outcomes across exchanges, it provides users with **accurate, realistic, and trustworthy analytics** that cut through hype and help guide informed decision-making.

