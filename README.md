# Open Release Evidence (ORE) v0.1
**Status: draft for public review.** Not an adopted standard, formal certification, or an assurance of software safety. Key words MUST, SHOULD, and MAY describe requirements of this draft profile.

## 1. Scope
ORE lets a deploying organisation independently evaluate a specific release and gives auditors a traceable account of what checks were applied. It complements MCP (tool access), in-toto/DSSE (attestation formats and signatures), SLSA (build provenance), and existing test/approval systems. It does not prescribe a factory architecture, test framework, risk policy, or model. It does not prove that a test suite is sufficient, an organisation is compliant, an approval was wise, or software was actually deployed.

## 2. Roles and trust
The factory builds. A test issuer attests to test runs; the deployment policy determines which issuers and test suites are independent and acceptable. A reviewer records a named, attributable decision only when policy requires it. A gate evaluates the release, controls the deployment adapter, and signs the resulting decision. An auditor inspects the resulting evidence. Deployers provision trusted public keys and issuer-to-role mappings independently of any receipt. A signature authenticates bytes under a key; the local trust configuration determines what that key may attest to. Assertions of independence in receipts are insufficient.

## 3. Release Receipt
Use a DSSE-signed in-toto Statement v1 with exactly one subject. The subject holds a descriptive name and the SHA-256 digest of the exact artifact bytes (the manifest for an OCI release). A mutable tag is never an identity. The draft predicate type is `https://www.karmaedv.ch/standards/ore/v0.1/release-receipt`. This is a type identifier, not a required network lookup. The predicate holds profile version, target environment, unique deployment intent ID, policy SHA-256, decision time in UTC, evidence pointers (type and SHA-256 of the exact envelope bytes), decision, and reason. Do not reserialize an envelope before checking its pointer. The gate signer is authenticated from the verified envelope and trust profile, never from a name in the payload. Use DSSE PAE, distinct configured keys per role, and local Ed25519 public keys for the initial interoperability profile. Keys and trust configuration are supplied out of band. Verify without dereferencing arbitrary receipt-supplied URLs: evidence is supplied by digest through an approved store or bundle.

### Required evidence
- **Build:** a signed SLSA v1 provenance statement for the exact subject, with accepted builder/source under the deployment policy.
- **Tests:** an in-toto Test Result statement from an authorised test issuer over the same subject; the v0.1 policy MUST pin the accepted evaluation-suite identity and immutable digest via an agreed deployment adapter. A success claim must be validated under the pinned test predicate and adapter; unknown formats or missing required outcomes fail closed. Separate the test issuer from the builder in the pilot.
- **Approval:** if policy requires it, an attributable signed decision with subject digest, target, policy digest, intent ID and expiry. A rejection is not approval. CHAP references may help locate approval evidence; they are not proof that the gate checked it. Do not assume an optional upstream digest is supported in every CHAP deployment.

## 4. Gate and verifier
1. Obtain the artifact digest, intended target, intent ID and active policy from trusted deployment context. Verify evidence envelopes, issuer-role mappings, selected schema/predicate version, exact subject binding and policy constraints. Reject duplicate JSON keys and ambiguous evidence. Apply configured age bounds and issuer/key revocation rules.
2. Allow only when all required evidence resolves, is authorised, matches the subject and passes. Otherwise do not deploy. Report actionable outcomes: `ok`, `artifact-mismatch`, `missing-approval`, `untrusted-test-issuer`, `policy-mismatch`, `expired-evidence`, or `invalid-evidence`. Malformed, ambiguous, unknown required types and unavailable evidence are invalid; denial labels never grant permission.
3. Bind dispatch to the exact digest and target checked. Enforce a single-use intent at the deployment gate, with local replay state. Do not resolve a tag again after approval. Sign the gate decision and keep it with the checked evidence. A consumer MUST check it against its own context and trust policy; it MUST NOT deploy solely because another gate recorded allow. Observing the deployment adapter’s effects is separate from verifying an attestation.
4. Audit may run later. Preserve evidence, policy versions, and relevant trust material under local retention and access controls. State “unverifiable” if evidence is unavailable; do not infer fraud. Redact copies only as clearly labelled derivatives: editing signed bytes invalidates their signature.

## 5. Worked example
A synthetic public demo app produces OCI manifests A and B under the same `demo:1.0` tag. An independent runner tests A with a pinned suite that the factory did not see during authoring; the production policy also requires a named approver for A. Valid receipt and trusted evidence allow the A deployment to a simulated sink. Reusing A’s receipt with B is denied. New passing results for B alone still do not authorise B. A test from an untrusted issuer is also denied. Confirm the sink observes no dispatch on denial. No customer data or actual production deployment is required.

## 6. Conformance and roadmap
Publish versioned JSON Schema, machine-readable test vectors with expected verdicts, signed interoperability fixtures and observed sink results. Start with two independently implemented producers and a common verifier; a second verifier should later reproduce the outcomes. Separate schema equivalence, cryptographic validation, policy enforcement, and deployment observation in reports. The draft fixtures, if checkout contains only unsigned scenario data, do not constitute a passing interoperability test. Predicate extension rules, revocation/time policy formats, and signed adapter mapping profiles are open design questions. Breaking changes require a new profile version. No conformance claim is made until these pieces have been run end to end.

## 7. Privacy and limitations
Bundle references and minimal signed claims, not private prompts, credentials, source code, or full logs. Treat even hashes and identifiers as potentially sensitive. Invalid or missing evidence says only that the release could not be verified under a given policy. Trusted issuers can err or be compromised. Isolation, testing, key lifecycle, revocation, and enforcement remain operational responsibilities.

## References
- https://github.com/in-toto/attestation/blob/main/spec/v1/statement.md
- https://github.com/secure-systems-lab/dsse/blob/master/protocol.md
- https://slsa.dev/spec/v1.2/build-provenance
- https://github.com/in-toto/attestation/blob/main/spec/predicates/test-result.md
- https://trace.agentrust-io.com/docs/crosswalks/chap-review-decisions/
