# abaxCFO

Website for abaxCFO by AbaxGrid: the CFO who speaks law and tax.

Sections: hero, why abaxCFO vs a regular CFO (comparison with full-time and typical fractional CFOs), who it's for, services, how it works, about, a quote and proposal generator, FAQ and contact.

A prospective client answers a short questionnaire (company, country, industry, revenue, entities, complexity, reporting, services, current state of finance, start date, site visits). The page estimates a monthly retainer as they go and builds a full proposal they can download as a PDF.

Open `index.html#example` to see a worked example based on a generic Finance Director request for a Venezuela operation with a US parent.

## How the fee is calculated

1. **Days per month** = (1 leadership day + days for each selected service) × revenue factor × entities factor × finance-state factor, between 4 and 20.
2. **Day rate** by volume: US$950 (up to 8 days), US$875 (9–12), US$850 (13+).
3. **Complexity premium** on the rate, capped at 25%: multiple currencies, high inflation, sanctions/OFAC, foreign parent, regulated industry, IFRS or US GAAP reporting, start within 2 weeks.
4. **Monthly retainer** = days × rate, rounded to US$250. A set-up phase for the first 3 months applies when the finance function is partly in place (×1.25 days) or starting from scratch (×1.5 days).

Terms in every proposal: extra days at the day rate, ad-hoc hours, a performance bonus of up to 15% of annual fees, delivery from Panama, travel billed separately at cost, a 6-month initial term and 30 days' notice.

## Customizing

Edit the `PROVIDER` object (name, contact details, credentials) and the `Q` object (options, service days and premiums) near the top of the script in `index.html`. The `EXAMPLE` object holds the worked example.

## Hosting

It is a single static file. Serve it with GitHub Pages or any static host. PDF export uses html2pdf.js from cdnjs.

## Languages

English is the default; Spanish and Portuguese are in `i18n.js`, keyed by the English source text. The EN · ES · PT switch translates the page, the quote tool, the ROI calculator, the proposal and the PDF. To change wording, edit the English in `index.html` and the matching key in `i18n.js`.
