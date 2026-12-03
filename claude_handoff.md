# AUTOWORTH INDIA — CLAUDE DEVELOPMENT HANDOFF

## 1. Project objective

Build a free, independent used-car valuation website for the Indian automotive market.

The website will help users understand the estimated resale value of their cars.

The website will earn revenue through display advertisements only.

All valuation features must remain free.

## 2. Design direction

Minimal and modern.

Design requirements:
- White background
- Charcoal typography
- Subtle green accent colour
- Clean typography
- Generous spacing
- Simple form controls
- Professional automotive appearance
- Mobile-first responsive layout

Avoid:
- Excessive animations
- Cluttered layouts
- Too many colours
- Aggressive advertisements
- Forced registration

## 3. Technology requirements

Prefer a lightweight static website.

Recommended:
- Astro or a similarly lightweight static framework
- HTML, CSS and JavaScript/TypeScript
- Local structured JSON for vehicle information
- GitHub repository for source control
- GitHub Pages for initial hosting, if compatible with the chosen architecture

No paid APIs.
No paid databases.
No paid AI services.
No subscription dependencies.

Explain any additional dependency before introducing it.

## 4. Initial pages

### Homepage
- Brand identity
- Main headline: Know what your car is really worth.
- Start valuation button
- Car valuation form
- Explanation of the valuation process
- Popular car models
- Frequently asked questions

### Valuation form
Collect:
- Manufacturer
- Model
- Variant
- Manufacturing year
- Registration year
- City
- Fuel type
- Transmission
- Kilometres driven
- Number of previous owners
- Vehicle condition
- Accident history

### Results page
Display:
- Estimated fair market value
- Private seller range
- Dealer purchase estimate
- Quick-sale estimate
- Valuation confidence
- Explanation of adjustments
- Comparable data coverage

### Additional pages
- About us
- How valuation works
- Methodology
- Privacy policy
- Contact

## 5. Initial vehicle coverage

Use the first 20 models defined in INITIAL_CAR_COVERAGE.md.

Keep vehicle manufacturers, models, variants and generations in separate structured data files.

Do not hardcode vehicle options throughout the UI.

## 6. Valuation engine

Build a modular valuation engine.

It must eventually consider:
- Vehicle age
- Generation and variant
- Mileage
- City
- Condition
- Ownership
- Accident history
- Comparable listings
- Actual transaction prices where available

Use weighted comparable prices and robust statistical methods where sufficient data exists.

Do not fabricate:
- Market prices
- Listing sources
- Transaction records
- Confidence scores

If reliable data is unavailable, show an insufficient-data message.

Demo data must be clearly labelled and must never be presented as actual market prices.

## 7. SEO requirements

- Search-engine-friendly page structure
- Unique page titles and meta descriptions
- Semantic HTML
- Clean URLs
- Sitemap
- Robots.txt
- Canonical URLs
- Structured data only where accurate and appropriate
- Fast loading
- Mobile-friendly design

Avoid automatically generating hundreds of thin model pages.

## 8. Advertising

Prepare non-intrusive advertisement placeholders.

Do not insert fake advertisements.

Do not integrate advertising scripts before approval and configuration.

Never obstruct the main valuation form with advertisements.

## 9. Privacy and security

- Do not collect unnecessary personal information.
- No mandatory account creation.
- No unnecessary tracking.
- Explain any data collection clearly.
- Do not expose user-submitted vehicle details publicly.

## 10. Development phases

Phase 1: Responsive homepage and vehicle form.

Phase 2: Vehicle database and selection logic.

Phase 3: Modular valuation engine.

Phase 4: Results and confidence interface.

Phase 5: SEO, performance and accessibility.

Phase 6: Testing and deployment.

## 11. Acceptance criteria

The website must:
- Work on mobile and desktop.
- Have functional vehicle selection.
- Validate all required inputs.
- Display appropriate insufficient-data messages.
- Never fabricate a valuation.
- Have a clean and consistent design.
- Load without paid services.
- Be deployable using free hosting.

## 12. Instructions to Claude

First inspect the existing repository and all project documentation.

Do not overwrite existing documentation unnecessarily.

Then:
1. Propose the implementation architecture.
2. Explain any limitations.
3. Implement Phase 1.
4. Test all interactions.
5. Document how to run and deploy the website.
6. List unfinished tasks.

Do not start building a fake live pricing database.

The founder makes all product and financial decisions.
