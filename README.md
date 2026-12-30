# grant-proposal-ai

English | [中文](README.cn.md) · [Research Skillbox](https://github.com/windyvictor/research-skillbox)

Argument building, revision and compliance checks for Chinese research grant proposals: the National Natural Science Foundation of China (NSFC), the National Social Science Fund of China (NSSFC), and provincial programs.

## What it does

- Straightens the argument from research question to known results, gap, planned work and feasibility before editing prose
- Follows the revised 2026 NSFC outline, with specific guidance for theorem-based projects in mathematics and optimization
- Checks outline, eligibility, application limits, budget and application codes against the call for the relevant year
- Helps prepare the required statement on the use of generative AI

NSFC does not allow proposals generated directly by generative AI. The skill works from the applicant's own draft: it diagnoses, outlines and revises paragraph by paragraph. Without a draft, it asks questions and returns a paragraph plan.

## Contents

- `SKILL.md`: routing by funder, limits on AI drafting, delivery rules
- `references/nsfc-writing.md`: how to write each NSFC section
- `references/nsfc-rules-2026.md`: NSFC requirements for 2026, replaced every year
- `references/proposal-writing-guide.md`: NSSFC guidance and prompts adapted from a 2024 book
- `references/research-plan-design.md`: mapping questions to methods, materials and validation
- `references/current-call-check.md`: checks for other funders
- `evals/`: test cases for maintenance, not yet run

## Install

```bash
git clone https://github.com/windyvictor/grant-proposal-ai.git
ln -s "$PWD/grant-proposal-ai" ~/.agents/skills/grant-proposal-ai
```

## License

MIT. Referenced books, calls and official materials retain their original rights.
