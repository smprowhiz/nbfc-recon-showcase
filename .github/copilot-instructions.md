# AI Coding Agent Instructions for NBFC Recon Showcase

## Project Overview
This is a **showcase/demo application** for NBFC (Non-Banking Financial Company) reconciliation processes. Currently contains business documentation, with plans to add a simple implementation for demonstration purposes.

## Project Structure
```
/
├── .github/
│   └── copilot-instructions.md  # AI agent guidance
├── config.json                 # API keys and settings (gitignored)
├── config.template.json         # Configuration template
├── .gitignore                   # Excludes sensitive files
├── NBFC Recon.docx             # Business requirements and process documentation
├── NBFC Recon.pdf              # PDF version for sharing
└── ~$FC Recon.docx             # Temporary Office file (ignore)
```

## Working with This Project

### Document-First Approach
- **Primary Source**: `NBFC Recon.docx` contains the main business requirements
- **Distribution**: `NBFC Recon.pdf` is the shareable version
- Keep both formats in sync when making updates

### Key Concepts
- **NBFC**: Non-Banking Financial Companies - provide banking services without a banking license
- **Reconciliation**: Matching and verifying transactions between different data sources
- **Goal**: Create a simple demo showing reconciliation workflows
- **AI Integration**: Uses Google Gemini LLM for intelligent data matching and analysis

### Configuration Setup
- **API Keys**: Stored in `config.json` (gitignored for security)
- **Template**: Use `config.template.json` as a starting point
- **Gemini Integration**: Free Gemini Pro model for AI-powered reconciliation features

### Development Approach for Demo Implementation
When adding code to demonstrate reconciliation concepts:

1. **Keep it simple and clear**:
   ```
   src/
   ├── data/              # Sample transaction files (CSV, JSON)
   ├── reconciliation/    # Core matching logic
   ├── reports/           # Simple output generation
   └── examples/          # Demo scripts and workflows
   ```

2. **Focus on demonstration over production concerns**:
   - Use standard data types (float is fine for demo purposes)
   - Simple file-based data sources (CSV, JSON)
   - Basic matching algorithms to show concepts
   - Clear, readable code over optimization

3. **Demo-friendly patterns**:
   - Include sample data files with realistic but anonymized transactions
   - Add simple CLI scripts to run reconciliation examples
   - Generate easy-to-understand reports (HTML, CSV)
   - Include step-by-step examples in documentation

### File Naming Conventions
- Use clear, descriptive names: `sample-transactions.csv`, `reconcile-demo.py`, `report-generator.js`
- Include example data: `bank-statements/`, `nbfc-records/`, `matched-results/`

### Next Steps for Demo Development
1. Review `NBFC Recon.docx` to understand the business process
2. Create sample transaction data that demonstrates common reconciliation scenarios
3. Build simple matching algorithms (exact match, fuzzy match, date ranges)
4. Add basic reporting to show matched/unmatched transactions
5. Include a README with step-by-step demo instructions

## Example Use Cases to Implement
- Match bank transactions with NBFC loan disbursements
- Identify discrepancies in payment records
- Generate reconciliation reports showing matches and exceptions