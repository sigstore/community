SRAC Example for the Sigstore Claimant Model

Overview

Safety Relevance Assertion Capability (SRAC) is an SPDX-based approach for representing software safety context, including safety analyses, decisions, evidence, and system impact assessments.



This document illustrates how existing Sigstore components can be applied to SRAC artifacts.



Example Artifacts

An SRAC workflow may produce:



AnalysisTrigger records

SystemImpactAnalysis records

Decision records

Supporting evidence

SPDX Bundles containing safety context

These artifacts can be signed and verified using Sigstore capabilities.



Identity

Fulcio-issued certificates may be used to associate assertions with an identified contributor, organization, or CI/CD workflow.



Integrity

Cosign signatures can be applied to SPDX Bundles or other SRAC artifacts to ensure integrity.



Transparency

Signed SRAC artifacts may be recorded in Rekor to provide transparency and auditability.



Verification

Consumers can verify:



Artifact integrity

Signing identity

Transparency log inclusion

before relying on safety-related assertions.



Relationship to Attestations

SRAC information may also be represented within in-toto attestations and protected using existing Sigstore workflows.



Summary

Existing Sigstore capabilities provide a mechanism for establishing integrity, identity, and transparency for SRAC artifacts without requiring changes to the Sigstore architecture.

