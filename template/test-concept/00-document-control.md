# Document Control

<!-- INSTRUCTION
Purpose: Identify the document and make its lifecycle auditable.
What to document:
- Unique document ID, title, product name and the product release under test.
- Template version this document was created from.
- Revision history with author, reviewer, approver and reference to the merge commit / tag.
Guidance: The test concept must be approved BEFORE formal test execution starts (test planning evidence).
-->

| Field                   | Value                         |
|-------------------------|-------------------------------|
| Document ID             | {{document_id}}               |
| Title                   | Test Concept – {{product_name}} |
| Product release under test | {{product_name}} {{product_version}} |
| Template version        | {{template_version}}          |
| Status                  | {{draft / in review / released}} |

## Revision History

| Revision | Date         | Author     | Reviewer     | Approver     | Change summary       | Reference (tag / PR) |
|----------|--------------|------------|--------------|--------------|----------------------|----------------------|
| 0.1      | {{YYYY-MM-DD}} | {{name}} | {{name}}     | –            | Initial draft        | {{link}}             |
