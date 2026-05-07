# MAS TRM Control Model

> A minimal machine-readable control model for MAS TRM-inspired compliance automation.

This repository is part of **CodeYourCompliance**.

CodeYourCompliance explores how regulatory expectations can be translated into reusable technical structures: control models, evidence requirements, policy logic, and audit narratives.

The core thesis is simple:

> Compliance is not documentation. It is replayable, timestamped, verifiable evidence.

## Project Origin and Attribution

This repository is part of **CodeYourCompliance**, a public technical project exploring MAS TRM-inspired compliance automation through replayable evidence, policy-as-code, and audit-ready evidence structures.

- Website: https://www.codeyourcompliance.com
- GitHub organization: https://github.com/codeyourcompliance
- Related repository: https://github.com/codeyourcompliance/evidence-validation-pipeline

This repository is the original public CodeYourCompliance implementation track for the `mas-trm-control-model` pattern.

If you reference, fork, adapt, or discuss this project, please preserve attribution to CodeYourCompliance and link back to the original repository.

## Boundary

MAS TRM-inspired means engineering interpretation. It does not mean MAS approval, certified compliance, legal advice, regulatory advice, or audit sufficiency.

This project does not claim that MAS TRM prescribes JSON, YAML, OPA, Rego, Ansible, Python, SHA256, or any specific implementation pattern.

The purpose is narrower: to explore how MAS TRM-inspired control expectations can be represented as machine-readable structures that support evidence collection, verification, policy evaluation, and audit narrative generation.

## Purpose

The `mas-trm-control-model` project is intended to define a minimal control representation layer for selected MAS TRM-inspired control areas.

The first public phase is deliberately narrow:

- control objective
- evidence requirement
- evidence type
- validation logic reference
- policy evaluation boundary
- audit narrative mapping

The goal is not to cover all MAS TRM domains at once.

The goal is to define a stable structure for translating selected control expectations into evidence-aware, automation-ready formats.

## Current Focus

Early control modeling will focus on control areas that are easier to make observable and machine-evaluable:

- cryptographic lifecycle evidence
- secure communications evidence
- read-only evidence collection
- evidence integrity verification
- logging and auditability
- access and identity evidence patterns

These areas are useful because they can be connected to concrete technical facts and replayable evidence packages.

## Relationship to Evidence Validation Pipeline

This repository defines the control model.

The companion repository demonstrates how evidence can be collected, verified, evaluated, and translated into an audit narrative:

https://github.com/codeyourcompliance/evidence-validation-pipeline

The relationship is:

```text
control expectation
-> evidence requirement
-> evidence package
-> integrity verification
-> derived facts
-> policy evaluation
-> audit narrative
```

The control model should define what evidence is required.

The evidence validation pipeline should show how that evidence can be collected, verified, and evaluated.

## Planned Repository Structure

```text
/controls
/evidence
/schemas
/policies
/examples
/docs
```

## Initial Control Shape

A minimal control object may look like this:

```yaml
control_id: MAS-TRM-DEMO-001
title: "Technical evidence should be verifiable before policy evaluation"
control_objective: "Support evidence integrity, traceability, and replayability"
evidence_required:
  - evidence_type: timestamped_evidence_package
  - evidence_type: integrity_hash
  - evidence_type: collector_metadata
validation:
  policy_engine: opa
  input_boundary: verified_facts_only
narrative:
  output_type: audit_narrative
  limitation_required: true
```

This is a modeling example. It is not a MAS clause mapping and should not be treated as a regulatory interpretation.

## What This Repository Is Not

This repository is not a complete MAS TRM control library.

It is not an official MAS document.

It is not legal, regulatory, audit, or certification advice.

It does not replace formal control ownership, risk assessment, independent audit, governance review, or regulatory interpretation.

## Reuse and Reference

If you use this repository as a reference, preserve the origin link and attribution:

```text
Source: CodeYourCompliance MAS TRM Control Model
https://github.com/codeyourcompliance/mas-trm-control-model
```

## Notes

**MAS TRM** refers to the **Monetary Authority of Singapore Technology Risk Management Guidelines**.
Official MAS page: https://www.mas.gov.sg/regulation/guidelines/technology-risk-management-guidelines

**OPA** refers to Open Policy Agent. **Rego** is its policy language.
Official OPA documentation: https://www.openpolicyagent.org/docs
