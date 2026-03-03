# Workflow: Pricing Analysis

## Trigger
When `/pricing-analysis` is invoked, or when a pricing question needs a structured answer.

## Inputs Needed
- Which rail or feature to analyze (e.g., ACH, wires, international payments, etc.)
- Specific question to answer (e.g., "Should we waive wire fees?" or "What's the right FX markup?")

## Process

### Step 1: Define the Question
- Clarify: What pricing decision are we making? Who decides? What's the deadline?
- Frame: Is this a loss leader question (drive engagement) or a margin question (unit economics)?

### Step 2: Gather Rail Costs
- Read `Knowledge/Reference/payments-domain.md` for rail mechanics, costs, and pricing philosophy
- Read `Knowledge/Reference/banking-domain.md` for account structure and BaaS model context
- Identify: cost to [COMPANY] per transaction, volume estimates, variable vs fixed costs

### Step 3: Pull Competitor Data
- Read `Knowledge/Research/competitors.md` for competitor pricing
- Read `Knowledge/Research/wire-pricing-benchmark.md` or `Knowledge/Research/Cross_Border_Payment_Provider_Pricing_Benchmark_2025.md` if relevant
- Build comparison table: what do Mercury, Brex, Relay, Ramp charge?

### Step 4: Model Scenarios
- Create 2-3 pricing scenarios with revenue and cost projections
- Calculate unit economics per scenario
- Model at current volume AND at 10x scale
- Factor in the loss leader equation: how does this pricing affect funding conversion?

### Step 5: Draft Memo
- Use `Templates/pricing-memo.md`
- Lead with recommendation, not analysis
- Include competitor comparison table, unit economics, scenarios, risks
- Flag [bank partner] approval requirements and timeline

### Step 6: Review
- Apply `reviewers/finance.md` lens: Do the unit economics work? What's the margin impact?
- Apply `reviewers/commercial.md` lens: Is this competitive? Will merchants care?
- Format for [CFO]: they need docs shared upfront for async review

## Output
- Pricing memo saved to relevant `Projects/` folder or `_temp/`

## Quality Checks
- [ ] Recommendation is clear and specific (not "it depends")
- [ ] All cost figures have sources or are flagged as estimates
- [ ] Competitor comparison uses current data
- [ ] Loss leader impact on funding conversion is addressed
- [ ] [bank partner] approval requirements are flagged
