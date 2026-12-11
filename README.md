# Job Search OS

A model-agnostic, evidence-first job-search playbook for evaluating openings, prioritizing applications, researching employers, and preparing credible outreach.

This repository packages a repeatable workflow as an [Agent Skill](https://agentskills.io/) so it can be used in compatible AI tools. It is an instruction and evaluation framework, not a job board, browser automation product, or application-submission bot.

## What it does

The workflow separates two questions that are often incorrectly combined:

1. **Candidate Fit (0–100):** how closely the candidate's verified experience matches the actual role.
2. **Pursuit Priority (0–100):** whether this particular opening deserves attention now, considering freshness, access, compensation, hiring credibility, and other practical factors.

It supports five operating modes:

| Mode | Purpose | What it deliberately does not do |
|---|---|---|
| `TRIAGE` | Compare one or more supplied job postings using hard gates and the two scores. | No deep company research or outreach draft. |
| `SCREENSHOT TRIAGE` | Turn job-board screenshots into verified, canonical job postings, then triage them. | Does not treat screenshot text as a complete job description. |
| `SOURCE SWEEP` | Search a named source for roles matching a supplied candidate profile. | Does not imply exhaustive coverage when access is limited. |
| `DEEP DIVE` | Research one role and employer, map verified candidate evidence, and prepare one tailored outreach message. | Does not send messages or submit applications. |
| `FINAL-DRAFT CHECK` | Review a candidate-edited outreach draft for material factual or credibility defects. | No cosmetic rewrites when the draft is already sound. |

## Quick start

1. Download the repository or the standalone skill ZIP.
2. Install `job-search-analyst/` in an Agent Skills-compatible client (see [platform compatibility](PLATFORM_COMPATIBILITY.md)).
3. Create a **private** candidate profile using [`candidate-profile-template.md`](job-search-analyst/assets/candidate-profile-template.md). Add a résumé and evidence bank privately where the AI tool supports files.
4. Start with one job URL:

   ```text
   TRIAGE

   Evaluate this job using the Job Search OS workflow:
   [job URL]
   ```

5. For a serious finalist, run:

   ```text
   DEEP DIVE

   Research this role and prepare one evidence-based outreach draft:
   [job URL]
   ```

6. Calibrate your hard gates and compensation anchors before relying on scores. See the [scoring rubric](job-search-analyst/references/scoring-rubric.md).

## Design principles

- **Hard gates before scores.** A failed non-negotiable constraint is not rescued by a prestigious company or high keyword overlap.
- **Evidence before claims.** Distinguish the candidate's direct ownership, team outcomes, adjacent experience, and unsupported inference.
- **Primary sources first.** Prefer the employer's current posting and original company sources over job-board mirrors and search snippets.
- **Dates matter.** Separate the original posting date from a crawl, indexing, or repost date.
- **Fit and timing are different.** A strong candidate-role match can still be a poor use of time if the opening is stale, inaccessible, or commercially unattractive.
- **Unknown is not confirmed.** Mark missing data as unknown, explain its effect, and avoid false precision.
- **Human approval remains required.** Drafts are for review; the skill does not apply, send, or submit on the candidate's behalf.

## Repository structure

```text
job-search-os/
├── README.md
├── PLATFORM_COMPATIBILITY.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── LICENSE
└── job-search-analyst/
    ├── SKILL.md
    ├── references/
    │   ├── scoring-rubric.md
    │   ├── research-standards.md
    │   └── output-contracts.md
    └── assets/
        ├── candidate-profile-template.md
        └── job-intake-template.md
```

## Privacy: keep personal data out of the public repository

This repository contains reusable instructions and blank templates only. Do **not** commit a real résumé, career evidence bank, candidate preferences, compensation floor, location constraints, contact list, outreach examples, application tracker, or private job-search notes.

Create a separate private project or local copy for personal information. The blank templates are designed to be copied and completed privately. Review every file before publishing changes; a public repository is visible to anyone.

## Limitations

The skill can only browse job postings, inspect screenshots, access files, or identify people when the host AI product provides the relevant tools and permissions. It must report when a page is inaccessible or a search is incomplete. It cannot establish that an employer is hiring, infer an internal reporting line, guarantee a response, or submit an application without an explicit user-approved workflow.

## Contributing

Suggestions and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please use fictional or fully anonymized examples; never include another person's résumé, contact details, or private recruiting information.

## License

The files in this repository are provided under the MIT License. See [`LICENSE`](LICENSE).
