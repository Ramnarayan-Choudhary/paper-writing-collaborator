# Paper Writing Collaborator

An AI writing partner for researchers who want clear prose and claims they can defend. Use it for a single sentence, a full paper, or a response to reviewers. The examples focus on ML and NLP. The same workflow works with empirical studies, theory, and replications.

[Read the skill](SKILL.md) · [Full writing guide](references/PAPER_WRITING_RULES.md) · [Worked examples](references/examples.md)

## Try it in one minute

For a chat assistant, attach the [full writing guide](references/PAPER_WRITING_RULES.md) and paste this fictional example. You can also give it to an agent with the skill installed.

> Follow the paper writing guide. Rewrite this as a two-sentence result and tell me what we still cannot conclude. Our draft says “Retrieval greatly improves reasoning.” On the same 200 questions, the retrieval system answered 162 correctly with 4,000 tokens. The baseline answered 148 correctly with 2,000 tokens.

A useful answer reports **81% versus 74% accuracy** and identifies the difference in token budgets. It leaves open how much retrieval contributed and whether the reasoning process changed.

## Install

The repository is a standalone skill. It works without the rest of AI Engineering OS. Keep `references/` next to `SKILL.md`. No additional scripts, packages, or API keys are required by the skill.

From the project root, choose the command for your tool.

**Codex**

```bash
git clone https://github.com/Ramnarayan-Choudhary/paper-writing-collaborator.git .agents/skills/paper-writing-collaborator
```

**Claude Code**

```bash
git clone https://github.com/Ramnarayan-Choudhary/paper-writing-collaborator.git .claude/skills/paper-writing-collaborator
```

For a personal installation across projects, use `~/.agents/skills/paper-writing-collaborator` or `~/.claude/skills/paper-writing-collaborator` as the destination. To install without Git, choose **Code → Download ZIP**, extract the folder, rename it to `paper-writing-collaborator`, and place it under your preferred skills directory.

In Codex, invoke `$paper-writing-collaborator`. In Claude Code, use `/paper-writing-collaborator`. For other tools with file access, point the assistant at `SKILL.md` in the cloned repository. See the [Codex guide](https://developers.openai.com/codex/skills/) and [Claude Code guide](https://code.claude.com/docs/en/skills) for discovery settings.

## Prompts for your own paper

Choose one task. Supply the relevant section and the evidence behind it. Share only material you are authorized to use with your assistant.

| Goal | Prompt |
| --- | --- |
| Plan the argument | Read the results and my notes. Give me two possible central questions, the strongest objection to each, and your recommended outline. |
| Draft together | Plan the introduction with me. Give each paragraph a purpose and wait for my feedback before drafting the first one. |
| Check the abstract | Trace every number and major claim to a table, proof, or citation. Return a corrected abstract under 150 words and list unresolved conflicts separately. |
| Understand a negative result | Keep the planned comparison visible. Explain what the result rules out, give a competing explanation, and propose one test that separates them. |
| Edit LaTeX | Shorten Section 3 by 20%. Preserve macros, labels, citation keys, and theorem assumptions. Give me a clean replacement. |
| Adapt to a venue | Preserve the general draft. Check the current official call for my track, prepare a shorter copy, and tell me what moved to the appendix. |
| Respond to reviewers | Compare each concern with the revision. Draft replies with section locations and separate completed changes from open requests. |

## Check the output

Can you locate the supporting evidence for the strongest sentence? Would the conclusion change if a missing comparison went the other way? Do the abstract and tables use the same denominator? Ask for the supporting passage or calculation when the answer is unclear.

The assistant can help identify gaps. The authors remain responsible for checking evidence, attribution, confidentiality, and venue requirements before submission.

## License

Released under the [MIT License](LICENSE). Originally developed as part of [AI Engineering OS](https://github.com/Ramnarayan-Choudhary/AI-Engineering-OS).
