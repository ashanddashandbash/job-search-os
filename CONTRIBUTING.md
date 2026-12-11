# Contributing

Contributions that improve accuracy, portability, clarity, or evaluation quality are welcome.

## Before opening an issue or pull request

- Use fictional or fully anonymized job descriptions and candidate profiles.
- Do not include real résumés, personal contact information, private recruiting conversations, application-tracker exports, or confidential employer data.
- Keep the core `SKILL.md` focused on workflow and routing. Put longer scoring details and research rules in `references/`.
- Avoid provider-specific instructions in the core skill unless they are necessary to complete the task. Put product-specific installation guidance in `PLATFORM_COMPATIBILITY.md`.
- Label proposed rules as recommendations or hypotheses when they are not verified facts.

## Suggested checks

1. Check that YAML frontmatter is valid and includes `name` and `description`.
2. Confirm that every relative reference from `SKILL.md` exists.
3. Test each mode against fictional job postings and anonymized candidate evidence.
4. Verify that unknown information remains unknown and that hard gates override scores.
5. Confirm that no example contains private or identifying data.
