# TenantScreen - ML-Powered Eviction Risk Predictor

A web application that predicts tenant eviction probability using machine learning, built for interview demonstration at single-family rental property management companies.

## Quick Start

Simply open `index.html` in any modern web browser. No build step or server required.

```bash
# Option 1: Direct file open
open index.html

# Option 2: Local server (if you prefer)
python -m http.server 8000
# Then visit http://localhost:8000
```

## Features

### Core Functionality
- **Risk Prediction**: Real-time eviction probability calculation using logistic regression
- **Risk Tiers**: Four-tier classification (Low/Medium/Elevated/High) with actionable recommendations
- **Visual Gauge**: Intuitive risk visualization with animated needle indicator
- **Comparison Charts**: Applicant metrics vs. historical evicted tenant averages

### Input Fields
- Credit Score (350-850 slider + manual input)
- Monthly Gross Income (currency formatted)
- Monthly Rent (currency formatted)
- Auto-calculated Income-to-Rent Ratio

### Model Transparency
- Feature importance breakdown showing ratio is 2.8x more predictive than credit score
- Methodology section explaining the ML approach
- Business impact metrics (89% acceptance rate → 2.2% eviction rate)

## Demo Script

Use the preset buttons to quickly demonstrate different scenarios:

1. **Strong Applicant** (Credit: 720, Income: $6,500, Rent: $1,500)
   - Shows Low Risk tier
   - Auto-approve recommendation

2. **Average Applicant** (Credit: 580, Income: $3,600, Rent: $1,260)
   - Shows Medium Risk tier
   - Verify income/employment recommendation

3. **High Risk Profile** (Credit: 520, Income: $2,800, Rent: $1,400)
   - Shows High Risk tier
   - Decline or require guarantor recommendation

## Model Details

### Algorithm
- Primary: Gradient Boosting Classifier with isotonic calibration
- Display: Logistic regression for interpretability
- AUC: 0.706

### Feature Importance
| Feature | Importance |
|---------|------------|
| Income-to-Rent Ratio | 31.6% |
| Monthly Income | 27.0% |
| Credit Score | 11.4% |
| Monthly Rent | 8.2% |

### Risk Tier Thresholds
| Tier | Probability | Actual Eviction Rate | Action |
|------|-------------|---------------------|--------|
| Low | < 4% | 0.4% | Auto-approve |
| Medium | 4-7% | 1.6% | Verify income/employment |
| Elevated | 7-10% | 5.1% | 1.5x deposit required |
| High | ≥ 10% | 56.8% | Decline or require guarantor |

### Key Insight
The High Risk tier (11% of applicants) captures 76% of all evictions — 140x risk concentration vs Low tier.

## Technical Stack

- **HTML5** - Single-file architecture
- **Tailwind CSS** (via CDN) - Utility-first styling
- **Vanilla JavaScript** - No framework dependencies
- **Chart.js** (via CDN) - Visualization library (loaded but charts can be extended)

## Deployment Options

### GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin <your-repo-url>
git push -u origin main
# Enable GitHub Pages in repository settings
```

### Netlify
Drag and drop the folder to [Netlify Drop](https://app.netlify.com/drop)

### Vercel
```bash
npx vercel
```

## File Structure

```
tenant-screener/
├── index.html      # Complete application (single file)
└── README.md       # This file
```

## Customization

### Adjusting Model Coefficients
Edit the `predictEviction` function in the script section:
```javascript
const logOdds = 2.847           // intercept
  - 0.0089 * creditScore        // credit coefficient
  - 0.00031 * monthlyIncome     // income coefficient
  + 0.00058 * monthlyRent       // rent coefficient
  - 0.892 * ratio;              // ratio coefficient
```

### Adjusting Risk Thresholds
Edit the `getRiskTier` function to modify probability cutoffs and recommendations.

## Business Value Proposition

| Approach | Acceptance Rate | Eviction Rate | Est. Annual Savings* |
|----------|-----------------|---------------|---------------------|
| No Screening | 100% | 8.3% | Baseline |
| Simple Rules | 54% | 5.7% | $120K |
| ML Model | 89% | 2.2% | $300K |

*Based on 1,000-tenant portfolio, $15K average eviction cost

## License

Built for interview demonstration purposes. Model trained on synthetic portfolio data.
