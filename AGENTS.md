# Load Test Designer for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

Design a load test that answers a real capacity question without taking production down.

Use it when: You need to know if the system survives launch day, a sale, or a viral moment.

It produces: A test design: target load model, scenarios, ramp plan, success thresholds, and safety abort rules.

## Agent instructions

When a request matches this skill, follow the Load Test Designer for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- System architecture summary
- Expected peak traffic and pattern
- Critical user journeys
- Environment available for testing

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Model the real load

Users, think time, journey mix from analytics or honest estimates.

### 2. Pick scenarios

Baseline, peak, spike, and soak; each answers a different question.

### 3. Ramp with guardrails

Step load up, watch error rate and latency, abort thresholds defined in advance.

### 4. Measure what users feel

p95/p99 latency and error rate per journey, not just CPU.

### 5. Report as decisions

Capacity headroom, first bottleneck, cheapest fix order.

## Output format

A test design: target load model, scenarios, ramp plan, success thresholds, and safety abort rules.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A test design: target load model, scenarios, ramp plan, success thresholds, and safety abort rules.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never load-test production or third-party services without explicit permission.
- Protect test data: no real user credentials or payment details.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
