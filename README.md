# MobiPay Fraud Detection and Risk Assessment

A four page Power BI report that monitors mobile money fraud, explores what is linked to it, and ranks cases for investigators.

**University group project** (BIPJ702 Business Intelligence Project, Durban University of Technology, 2026).
**My role (Ntwenhle Qwabe):** Group leader, data preparation and Power Query transformation.

> The data is **synthetic** (PaySim-style) and heavily enriched with fraud. The findings show patterns in this sample, not real world fraud rates.

## Business question
Where does fraud concentrate, and which cases should a fraud team investigate first?

## Headline numbers

| Transactions | Fraud cases | Fraud rate | Fraud value (currency not stated) | High-risk queue |
|---|---|---|---|---|
| 10,000 | 2,500 | 25% | 3.84 billion | 919 |

## Key findings
- **All fraud was in TRANSFER and CASH_OUT.** About 67% of transfers and 33% of cash-outs were fraudulent.
- **Larger amounts were more likely to be fraud,** yet about 51% of fraud cases were in the lowest amount band.
- **A clean balance record is no reassurance.** Only 8 of 664 low-band cash-out fraud cases showed an origin balance error.
- **Destination accounts appear to be rarely reused,** so screening for behaviour is likely to work better than blacklisting accounts.
- **The investigation queue is about half fraud,** compared with 25% in the whole sample.

## Recommendations
1. Focus monitoring on TRANSFER and CASH_OUT.
2. Add step-up checks or holds for those transactions above 1.5 million.
3. Work the queue by risk score, then value.
4. Screen for one-off accounts receiving very large amounts.
5. Record investigation outcomes and use them to recalibrate the risk score.

## Dashboards

### 1. Overview
![Fraud detection overview](images/overview.png)

### 2. Key drivers
![Key drivers of fraud](images/key-drivers.png)

### 3. Risk assessment and behaviour
![Risk assessment](images/risk-assessment.png)

### 4. Investigation queue
![Investigation queue](images/investigation-queue.png)

## How it was built
Power Query for cleaning and derived fields (amount bands, balance-error flags, risk score), DAX for measures, and Power BI Desktop for the report.

![Solution architecture](images/architecture.png)

## Limitations
- The risk score is rule-based and was not tested on separate data.
- Key influencers show associations, not causes.
- Time is simulated, and amounts are capped at 10,000,000.

## Files
The report, presentation and Power BI file are in [Mobipay Project folder](Mobipay%20Project%20folder). Opening the `.pbix` file requires Power BI Desktop on Windows.
