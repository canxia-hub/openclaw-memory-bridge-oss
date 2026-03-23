# Risk Disclosure

## 1. AI-generated content risk

This repository contains substantial AI-generated material.

Potential risks:
- hidden design errors
- overstated confidence
- incomplete edge-case handling
- stale assumptions from the originating workspace

## 2. Privacy risk

Memory systems can accidentally expose:
- user conversation content
- local file paths
- operational secrets
- archived task context

Never publish runtime memory blindly.

## 3. Prompt-injection risk

If historical memory is automatically injected into prompts, it may amplify:
- irrelevant context
- stale instructions
- adversarial content hidden in logs

This repository therefore recommends **manual context packet assembly** rather than auto-injection.

## 4. Dual-system drift risk

A major failure mode is accidentally creating a second competing truth source.

This repository explicitly warns against treating:
- Working Memory,
- archive,
- candidate,
- episode-like summary,
- context packet

as canonical long-term memory databases.

## 5. Operational risk

Before production adoption, you should validate:
- retention policy
- backup policy
- deletion policy
- audit trail requirements
- access control model
- legal/privacy constraints

## 6. Human review requirement

Use this repository only with human review.

If you are deploying to a real environment, conduct a security and privacy audit first.