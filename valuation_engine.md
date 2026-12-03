# Valuation Engine — India

## Objective
Estimate realistic used-car prices using comparable market data.

## User inputs
- Manufacturer
- Model
- Variant
- Manufacturing year
- Registration year
- City
- Kilometres driven
- Fuel type
- Transmission
- Number of owners
- Vehicle condition
- Accident history

## Outputs
1. Fair market estimate
2. Private seller price range
3. Dealer purchase estimate
4. Quick-sale estimate
5. Confidence level

## Valuation methodology

### Step 1
Identify the exact vehicle generation and variant.

### Step 2
Find comparable listings with matching or similar specifications.

### Step 3
Adjust comparable prices for:
- Vehicle age
- Mileage
- Condition
- City
- Ownership
- Accident history
- Market demand

### Step 4
Remove duplicate, suspicious and outdated listings.

### Step 5
Calculate a representative price range using robust statistics such as weighted median.

### Step 6
Calculate confidence based on:
- Number of comparable listings
- Data freshness
- Similarity of vehicles
- Availability of actual transaction prices

## Important safeguards
- Never fabricate market prices.
- Never present asking prices as completed transactions.
- Show insufficient-data warnings.
- Disclose that estimates are not guaranteed sale prices.
- Maintain a record of valuation methodology and data sources.

## Development strategy
Start with a transparent rule-based model.
Improve it using verified market data.
Consider machine learning only when sufficient quality data exists.
