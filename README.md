# Cíntia Panizzi

**QA Engineer at [CorralData](https://github.com/CorralData) · AI agent evaluation and release quality**

I test analytics software that answers questions and takes actions. My favourite test starts with a plausible answer and asks what would prove it wrong.

## One question, three ways to fail

> “Which region grew fastest last quarter? Send the answer to my team.”

| What I check | A failure a fluent answer can hide |
| --- | --- |
| Meaning | The agent ranks regions by total revenue instead of growth rate. |
| Access | The calculation includes a region the requester cannot see. |
| Action | The preview names the right team, but the agent sends to a wider audience. |

I use a small dataset where the revenue leader and the growth leader are different. Then I change the user's permissions and run the same question again. For delivery, I check the recipients recorded by a test inbox.

A good writing score can never compensate for a permission failure.

## How I make a release decision

1. **Identify the build.** Record the revision, environment, user role and feature flags behind the result.
2. **Challenge the check.** Introduce a known failure in a controlled fixture and make sure the test catches it.
3. **Reuse evidence carefully.** Rerun the affected checks when a dependency changes. Widen the regression suite when the impact is unclear.
4. **Verify the way back.** When testing a feature flag, measure how long the application takes to return to its original behaviour.

## Current work

I’m exploring how to select fewer regression tests without missing a release blocker, and how to separate hard safety checks from graded evaluations of answer quality.

**Tools I use** · Playwright · TypeScript · Node.js · SQL · GitHub Actions
