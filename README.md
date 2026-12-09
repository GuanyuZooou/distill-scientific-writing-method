# Distill Scientific Writing Method

English · [简体中文](README.zh-CN.md)

**When a researcher writes especially well, what editorial decisions can I learn from their work?**

I started with a practical question. When a paper makes a difficult result easy to follow, how did the writer decide what to show first, what the reader already knew, and how far the evidence let them go? I wanted to learn those decisions well enough to make them in a different paper, in my own words.

This Codex Skill turns a defined set of full-text papers into a playbook of conditional editing rules. For each proposed rule, you can see where the pattern occurs, whose writing decisions the evidence can support, and where the rule breaks down.

[Try an editorial decision](examples/results-opening/README.md) · [See how the method works](#how-the-method-works) · [Install and use](#install-and-use)

## Try an editorial decision

**Fictional method demonstration.** Two papers open Results with a measured comparison. A third defines a metric first, because otherwise the reader cannot tell what a positive number means. A fourth follows a journal template and offers little evidence about the researcher's own decision.

Would you keep “Always open Results with the comparison,” narrow it, or set it aside? The walkthrough gives you the source notes and lets you reveal the decision when you're ready. [Follow the evidence from observation to rule](examples/results-opening/README.md).

## How the method works

1. **Set the scope.** Name the target author and fix the set of full-text papers. Record optional commentary separately, alongside missing or unreadable material.
2. **Check who contributed the writing.** Use contribution statements and other evidence. Tier A has direct evidence of drafting or substantial writing leadership, Tier B indicates likely influence with unclear prose ownership, and Tier C provides context. Author position alone cannot establish writing ownership.
3. **Read each paper on its own.** Work through the text, figures, captions and supplement references. Record what each editorial choice does for the reader and where it can be checked. Give each paper and each commentary source its own dossier.
4. **State a hypothesis before testing it.** Turn any declared writing preference into a testable hypothesis and preserve its original wording. Also look for decisions that recur in papers without appearing in the commentary.
5. **Seek counterexamples.** Find the strongest exception to each leading rule and compare what the author says with what appears in the papers. Check for at least three mismatches when the corpus permits, and revisit patterns that depend heavily on commentary, a single paper or Tier C evidence.
6. **Check other explanations.** Ask whether the journal, article type, science, figure design, field convention or co-authors could explain the pattern.
7. **Rate the evidence.** A STRONG rule normally recurs in at least three independent Tier A/B papers. PROBABLE normally requires two independent sources, or one strong paper example and unusually explicit commentary. A one-off pattern or one with unclear ownership or unresolved confounding stays TENTATIVE. These are thresholds for judgement, with independence, exceptions and ownership all relevant.
8. **Write a rule someone else could use.** Say when to act, what to do and when to make an exception. Record the supporting and opposing evidence in the rule matrix, and carry the qualified guidance into the playbook. Leave tentative patterns out of firm recommendations.

The nine dimensions help ask the same questions across papers. They cover the **reader model**, **naming and vocabulary**, **information selection**, **detail budget**, **claim defence and qualification**, **narrative architecture**, **sentence and paragraph functions**, **figure-led storytelling**, and **anti-patterns**. [Read the nine analysis dimensions](skills/distill-scientific-writing-method/references/analysis-dimensions.md).

- [Evidence protocol](skills/distill-scientific-writing-method/references/evidence-protocol.md) explains corpus boundaries, writing ownership, confidence, hypothesis statuses and competing explanations.
- [Skill instructions](skills/distill-scientific-writing-method/SKILL.md#run-anti-confirmation-bias-checks) list the checks used to challenge candidate rules.
- [Output contract](skills/distill-scientific-writing-method/references/output-contract.md) specifies the source inventory, per-source dossiers, analysis files, rule-evidence CSV, playbook with hypothesis appendix, and completion report.

## Install and use

With Git and Codex available, run the commands for your shell from the project where you want to use the Skill. Clone the repository once and copy the full Skill folder so Codex can find its references and scripts.

**Windows PowerShell**

```powershell
git clone https://github.com/GuanyuZooou/distill-scientific-writing-method.git "$HOME/distill-scientific-writing-method"
New-Item -ItemType Directory -Path ".agents/skills" -Force | Out-Null
Copy-Item -Recurse "$HOME/distill-scientific-writing-method/skills/distill-scientific-writing-method" -Destination ".agents/skills"
```

**macOS or Linux**

```bash
git clone https://github.com/GuanyuZooou/distill-scientific-writing-method.git "$HOME/distill-scientific-writing-method"
mkdir -p .agents/skills
cp -R "$HOME/distill-scientific-writing-method/skills/distill-scientific-writing-method" .agents/skills/
```

For use across your projects, copy the folder to `~/.agents/skills`. Open Codex in the project and type `$` to select the Skill or paste the prompt below. Restart Codex if it does not appear. Python 3 runs the included scaffold and validation scripts. [Codex installation locations for Skills](https://developers.openai.com/api/reference/cli).

Put the full-text papers you have permission to use in `./corpus`. Replace the name and paths in the prompt as needed. If you have authorised commentary, give its location and ask Codex to track it as a separate evidence source.

```text
Use $distill-scientific-writing-method to study [author name] using every full-text paper in ./corpus. Write the extraction in English to ./extraction. For each candidate rule, show the source locations, authorship tiers, strongest counterexample, competing explanations and confidence. Keep the scope to the supplied papers and report any evidence gaps. Leave manuscript review for a separate task.
```

The [scaffold script](skills/distill-scientific-writing-method/scripts/scaffold_extraction.py) sets up the output files. The [validation script](skills/distill-scientific-writing-method/scripts/validate_extraction.py) checks their structure and selected rule-matrix fields. Readers still need to check the source evidence and editorial interpretation.

## From extracting a method to applying one

Use this project when your starting point is **a set of papers you want to learn from**. Use [Evidence-Based Scientific Writing Editor](https://github.com/GuanyuZooou/evidence-based-scientific-writing-editor#readme) when your starting point is **your own results, figures or draft** and you need to audit, plan, revise or draft a passage. The two Skills run independently. To try a rule you extracted, review its evidence and scope, then supply it yourself as context in a separate editing task.

## Who shaped the project

I’m Guanyu Zou, the maintainer. I defined the question behind the project and the standard for a useful result. A rule should explain an editorial choice, show the evidence and exceptions, and travel to another paper in the writer’s own words. I set the evidence and publication boundaries for this release. Codex helped explain the existing workflow, write and review the fictional example and bilingual documentation, and run the release checks. [Original Skill](https://github.com/GuanyuZooou/distill-scientific-writing-method/commit/b1d67630448fd70509d3e6a955bfd48d6354fe7b).

## Publication boundary and limits

The public repository shares the workflow, scripts and an original fictional demonstration. Keep private papers, supervision exchanges, source corpora, manuscripts and restricted derived work out of the repository. Use only material you have permission to share with your Codex environment. Paraphrase source evidence, record precise locators and respect permissions for any quotations. [Copyright and imitation boundary](skills/distill-scientific-writing-method/references/evidence-protocol.md#8-copyright-and-imitation-boundary).

Published papers show the final choices. Shared writing and limited variation across papers can leave ownership or transferability uncertain. The demonstration shows how a judgement can be traced and challenged. Actual author-level conclusions need evidence from the supplied corpus. [Authorship and alternative explanations](skills/distill-scientific-writing-method/references/evidence-protocol.md#7-author-fingerprint-versus-necessity).
