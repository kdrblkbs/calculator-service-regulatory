# Test Scope and Test Items

<!-- INSTRUCTION
Purpose: Define precisely what is tested and what is not.
What to document:
- Test items: every component (and its repository and version) of the release under test.
  Reuse the component inventory from the operations concept, chapter 02.
- Features to be tested, grouped e.g. by requirement area.
- Features NOT to be tested, each with a justification (e.g. unchanged since last release and covered by
  regression suite, third-party component validated by supplier).
- Quality characteristics in scope (functional suitability, security, performance, usability, …).
-->

## Test Items

| Component | Repository | Version / commit | Changed since last release |
|-----------|------------|------------------|----------------------------|
| {{backend-api}} | {{product-backend}} | {{v2.1.3}} | {{yes}} |

## Features to Be Tested

| Feature / requirement area | Requirement IDs | Risk class |
|----------------------------|-----------------|------------|
| {{User login}} | {{REQ-010 – REQ-015}} | {{high}} |

## Features Not to Be Tested

| Feature | Justification |
|---------|---------------|
| {{PDF export}} | {{unchanged; covered by automated regression suite}} |

## Quality Characteristics in Scope

{{e.g. functional suitability, security, performance efficiency, reliability.}}
