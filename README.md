# PCI Scoping Guide for Hybrid Cloud Environments

## Purpose
Help organizations scope PCI-DSS compliance in hybrid AWS/on-prem environments through practical templates, checklists, and real-world guidance.

## My Journey
I'm currently working on PCI scoping for a hybrid environment (AWS CDE + on-premises POPs) and documenting my process to help others facing similar challenges. This repository represents real-world learning and implementation—not theoretical compliance documentation.

**Background:** This project tracks my progress and shares practical tools as I build them.

**Why this matters:** Most PCI scoping guides are overly technical or too generic. This focuses on the specific challenges of hybrid cloud environments with actionable templates.

## Templates Included
- **Scoping inventory template** - Track systems, data flows, and scope decisions
- **Data flow documentation** - Map cardholder data movement across environments
- **Network segmentation checklist** - Validate isolation between in-scope and out-of-scope systems
- **AWS-specific scoping guide** - Common services and scope considerations
- **Hybrid environment decision framework** - Determine what's in-scope vs out-of-scope

## Current Focus
🚧 **Phase 1: Foundation (In Progress)**
- Creating scoping inventory spreadsheet
- Documenting AWS CDE architecture patterns
- Mapping data flows from on-prem to cloud

📋 **Coming Next:**
- Network segmentation validation templates
- Common pitfalls and lessons learned
- QSA interview preparation questions
- Evidence collection checklists

## What's Different About This Guide?

**Hybrid-First Approach:** Most guides focus on either cloud OR on-prem. This addresses the messy reality of both.

**Non-Technical Language:** Written for security/compliance professionals who may not be deeply technical.

**Template-Driven:** Actual spreadsheets and checklists you can use immediately, not just theory.

**Learning in Public:** Transparent about knowledge gaps and evolving understanding.

## Repository Structure
```
/templates          - Spreadsheets, checklists, and worksheets
/diagrams          - Network architecture templates (draw.io files)
/guides            - Step-by-step scoping processes
/examples          - Anonymized real-world scenarios
/questions         - Common QSA questions and how to prepare
```

## How to Use This Repository

**If you're scoping PCI for the first time:**
1. Start with `/guides/scoping-101.md` (coming soon)
2. Download the scoping inventory template
3. Map your data flows using the template
4. Use the decision framework to determine scope

**If you're working with AWS:**
1. Review `/guides/aws-cde-scoping.md`
2. Use the AWS service scope checklist
3. Document segmentation controls

**If you have a hybrid environment:**
1. Map integration points between on-prem and cloud
2. Use the hybrid data flow template
3. Validate segmentation at connection points

## Contributing

**I welcome contributions!** Especially:
- Feedback on templates (what works, what doesn't)
- Additional scenarios and use cases
- Corrections or improvements to documentation
- Real-world examples (anonymized)

**Not a contributor? You can still help:**
- ⭐ Star this repo if you find it useful
- 📢 Share with others working on PCI compliance
- 💬 Open an issue with questions or suggestions

## Disclaimer
This is educational material based on my learning journey. It is NOT:
- Legal advice
- Official PCI-DSS guidance
- A substitute for working with a QSA (Qualified Security Assessor)
- Guaranteed to meet your specific compliance requirements

Always consult with qualified professionals for your specific situation.

## Resources & References
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
- [AWS PCI-DSS Compliance](https://aws.amazon.com/compliance/pci-dss-level-1-faqs/)
- [PCI-DSS v4.0 Requirements](https://docs-prv.pcisecuritystandards.org/PCI%20DSS/Standard/PCI-DSS-v4_0.pdf)

## Project Status
🌱 **Early Stage** - Actively building and learning. Expect frequent updates and improvements.

**Last Updated:** November 15, 2025

## Connect
Found this helpful? Have questions? Feel free to open an issue or discussion!

---

*Building this in public to help others navigate PCI scoping in hybrid environments. Star ⭐ if this helps you!*
```

## Quick Next Steps:

1. **Copy this into your README.md** - Replace what you have

2. **Create folder structure:**
```
   /templates
   /diagrams
   /guides
   /examples
   /questions
```

3. **First file to create:** `/templates/scoping-inventory.md`
   - I can help you create this next!

4. **Commit message:** 
```
   "Initial README - PCI scoping guide for hybrid environments"
