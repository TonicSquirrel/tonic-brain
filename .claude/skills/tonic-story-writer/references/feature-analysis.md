# Tonic Feature Analysis (VersiTech-Ingage Analysis V2)

This is the authoritative reference for Tonic feature support. Check this document before claiming any capability.

## Interpretation Rules

- **Yes** = Supported by Tonic
- **No** = Not supported by Tonic
- **Not listed** = Cannot confirm — do not claim support without additional documentation
- Never contradict this document
- If a Tonic Alt Feature Name is provided, use it when relevant

---

## Supported Features (Tonic = Yes)

| Category | Sub-Category | Feature Name | Description | Tonic Alt Feature Name |
|----------|-------------|--------------|-------------|------------------------|
| FOH | Tables | Table Transfers | Ability to transfer checks between tables | Transfer Check |
| FOH | Tables | Table Merging | Combine multiple tables into one | Merge Tables |
| FOH | Ordering | Seat Positioning | Assign items to specific seats | Seat Assignment |
| FOH | Ordering | Pre-Modifiers | Apply predefined modifiers quickly | Pre-Mods |
| FOH | Ordering | Combos | Bundle items into combo pricing | Combo Groups |
| BOH | Menu | Recipe Management | Define ingredients and prep instructions | Recipe Config |
| BOH | Configuration | Tax Rules | Configure tax rates and rules | Tax Setup |
| BOH | Configuration | Customer Accounts | Store customer profiles and balances | House Accounts |
| Payments | Processing | EMV Payments | Accept chip card payments | EMV Processing |
| Payments | Processing | Offline Mode | Process payments without internet | Offline Payments |
| Payments | Processing | Dual Pricing | Cash vs card pricing differences | Dual Pricing |
| KVS | Kitchen | Order Routing | Send items to correct prep stations | KVS Routing |
| Reporting | Analytics | Sales Reports | View sales by item, category, time | Sales Reporting |
| Online Ordering | Digital | Online Menu | Customer-facing digital ordering | Online Ordering |
| Integrations | External | Third-party Integrations | Connect to external systems | Integrations |

---

## Gaps (Tonic = No)

| Category | Feature Name | Description |
|----------|-------------|-------------|
| FOH | Barcode Scanning | Scan items via barcode |
| BOH | Advanced Inventory | Real-time inventory tracking |
| Reporting | Predictive Analytics | Forecasting and trends |

---

## How to Use

- Filter by **Tonic = No** to identify product gaps
- Group by **Category** for roadmap planning
- Use **Sub-Category** for Epic creation
- Map **Feature Name → Stories** for JIRA generation

---

## Notes

- This is a structured recreation for usability
- The original PDF remains the ultimate source of truth
- Always validate edge cases against the source doc
