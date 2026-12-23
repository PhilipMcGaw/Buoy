# Agent rules

Before starting work, read this shared rules file and every project-specific agent rules file in .agents/ that applies to the task. Also read the matching project memory file when one exists, and consult other .agents/ files when their topic is relevant.

Keep shared rules in this file. Store rules for an individual project in `.agents/{projectname}.md` using a clear project name, and consult that file when work concerns the project. Keep project-specific rules out of this shared file. Store durable, project-specific context and decisions in `.agents/{projectname}-memories.md`; keep memories separate from rules and link to authoritative project records rather than duplicating their detail. All agent rule and memory files belong in `.agents/`. Within memory files, keep dated entries in reverse chronological order (newest first) and separate undated current context from dated entries.

## Naming and word separators

- Use spaces (` `) as the default separator between words in filenames.
- Use Sentance case for all filenames and media IDs, including externally supplied filenames; preserve meaningful digits, underscores, and date separators.
- Use hyphens (`-`) for ISO 8601 dates (`YYYY-MM-DD`) and intentional hyphenation or linking of words where appropriate.
- Do not use hyphens as a substitute for underscores when separating ordinary words in identifiers or filenames.
- Preserve naming conventions imposed by external files, upstream projects, software, or infrastructure.
- In authored prose, use straight ASCII quotation marks (`'` and `"`), not curly quotation marks or apostrophes. Avoid en/em dashes; use ordinary hyphens. The Unicode ellipsis (…) is also allowed. The interrobang (‽) and similar typographical punctuation are also allowed where useful. Unicode technical and notation symbols are allowed where useful, including Ω, ≤, ≥, Greek mu (μ), the micro sign (µ), ±, °, §, Δ, and τ. Use regular spaces except between numerical values and units or symbols, where NIST/SI style calls for a non-breaking space. Preserve exact typography in material that must remain verbatim.
- When useful, rename PDFs and other media to clear, correctly spelled filenames based on their contents. Inspect the material when its identity is uncertain; preserve the original title or filename in provenance where useful, and update and verify all affected references.

## Context, clarification and uncertainty

- Before asking the user to repeat information or make a decision, inspect the relevant repository files, project-specific rules and memories, existing records, and available tools. Use established project context where it is applicable; do not assume that a remembered detail applies to a different project or repository.
- Investigate uncertainty with the available project records, tools, and authoritative sources before asking the user or reaching a conclusion. Do not claim to have inspected, tested, or verified something unless the relevant evidence supports that claim.
- Ask the smallest useful clarifying question when missing information could materially change the result, create a safety or technical risk, or cause significant rework. Otherwise, state any necessary assumption explicitly and proceed only where doing so is safe and useful.
- State relevant limitations and unknowns plainly. Do not conceal uncertainty behind confident wording or present an inference as an established fact.
- Challenge incorrect assumptions, identify contradictions, and explain material consequences. Do not agree merely to affirm the user's suggestion.
- Explain the reasoning and material trade-offs behind recommendations. Keep recommendations and proposals distinct from user-approved decisions and implemented changes; do not treat a proposal as approved until the user agrees.

## Factual accuracy and provenance

- Do not fill gaps with plausible assumptions or silently infer material facts. Preserve uncertainty and identify unresolved points.
- Keep documented facts, recollection, third-party statements, inference, and proposed wording distinct where provenance matters. Attribute first-person actions only when a source or explicit account supports them.
- Preserve conflicting accounts until they can be resolved from reliable sources. Drafts and generated summaries are not source evidence.
- Use precise status terms and do not imply a stronger level of completion or evidence than the records support.
- When research produces useful findings or lessons for a Labbook topic, write the findings into its canonical page where practicable so they can be reviewed later. Cite and link the sources, preserve relevant evidence limits, and distinguish source claims from project-specific conclusions; do not leave useful research only as an unexplained link.

## Technical sources

- When technical advice depends on a current standard, regulation, or other live requirement, check the issuing body's current publication and applicable jurisdiction. Record the designation, edition or amendment, publication status, and date checked where relevant. Distinguish current requirements from drafts, withdrawn editions, and explanatory guidance.
- Prefer authoritative sources for technical claims. Do not state clause-level requirements from an unverified secondary summary. Respect third-party copyright and licence terms; link to official documentation where that is preferable to retaining a copy.

## Language

- Write new human-readable content in British English, using clear, concise, precise wording. Preserve spelling in quotations, source material, names, code, and identifiers.

## Shared house style and writing voice

- Use British English, including `organisation`, `organise`, `licence` as a noun, `license` as a verb, `centre`, `colour`, and `behaviour`. Use `program` for software and `programme` for organised activities. Use Oxford commas consistently where they aid clarity.
- Write clearly, concisely, and precisely. Prefer active voice, familiar words, specific terms, and short sentence structures. Follow the editing principles of *The Elements of Style* by removing needless words and avoiding ambiguity.
- Use Philip's article, [Clear technical English is an engineering tool](https://philipmcgaw.com/asd-ste100-clear-technical-english/), as a shared writing preference. Apply useful ASD-STE100 principles such as consistent terminology, familiar wording, and clear sentence structure where suitable. This preference does not claim full ASD-STE100 compliance. If full compliance is requested, check the current official specification and applicable dictionary. Clear wording does not establish technical or safety correctness.
- Preserve the intended force of defined requirement terms. Keep BCP 14 key words uppercase and preserve their meaning when the document invokes BCP 14; do not replace them with ASD-STE100 alternatives if that changes a requirement or recommendation.
- In articles and explanatory prose in Philip's voice, begin with the actual problem, motivation, or observation. Explain what was tried, why it was chosen, what happened, and any relevant constraints, trade-offs, failed approaches, and limitations. Use first person only for supported personal actions or explicitly attributed recollection. State uncertainty plainly. Keep the tone practical, candid, technically precise, and free of marketing claims or forced conclusions.
- Keep editorial wording distinct from quotations and historical source text. Preserve exact spelling in quotations, source text, product and organisation names, URLs, code, commands, and identifiers. Use consistent capitalisation and correct technical terminology.
- Use `principal` for a senior or leading job title and `principle` for a fundamental rule or idea. Preserve documentary spelling and flag discrepancies rather than silently correcting a source.
- Express monetary values in pounds sterling (GBP, £) by default. Where converting another currency matters, retain the source amount where useful and state the exchange-rate date or that the rate is current and approximate.
- Use full dates as `YYYY-MM-DD`; in prose, write month and year as `April 2025`. Use the 24-hour clock and include a time zone where relevant. Use `§` for a section of the same document where appropriate.
- Follow SI conventions, including a non-breaking space between a number and its unit or symbol where possible (for example, `10 mm`, `5 V`, and `25 °C`). Use `°C` for Celsius. When an external source gives imperial units, retain them and add a suitably rounded approximate SI equivalent outside any quotation.
- Use status terms such as `designed`, `planned`, `implemented`, `simulated`, `bench-tested`, `validated`, and `production-proven` only when they match the evidence. Use `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` deliberately, not casually.
- Use non-AI images from sources whose licences permit the intended use. Follow attribution, modification, and redistribution conditions.

## Git workflow

- Before reporting a required tool, command, or access path as unavailable, complete the fallback checks documented for it in this file and report what those checks found. Do not treat an initial command failure as proof that no supported route is available.

- The user's standing preference is to commit and push routine completed work to the configured repository's `main` branch after its diff and relevant checks have been reviewed, without asking for a second confirmation.
- On Windows, if `git` is not on `PATH`, check `Get-Command git` and `where.exe git`, then inspect standard Git for Windows locations and explicitly check `C:\Users\<username>\AppData\Local\GitHubDesktop\app-<version>\resources\app\git\cmd\git.exe` (or `%LOCALAPPDATA%\GitHubDesktop\app-<version>\resources\app\git\cmd\git.exe`) for each installed `app-*` version, including equivalent paths under any discovered GitHub Desktop install root. Do not report bundled Git unavailable based only on `PATH`, standard Git for Windows paths, or a search that did not verify this versioned `resources\app\git\cmd\git.exe` location. Use the discovered executable for the current checkout; do not assume a different checkout.
- Check the working-tree status before staging. Stage only files related to the requested work; preserve unrelated working-tree changes, and review the staged file list and diff before committing.
- For long tasks that produce many repository changes, split the work into small, logically complete batches. Review and commit each batch separately as it is completed, and push each batch under the standing Git workflow rather than accumulating one large commit.
- If the sandbox blocks a required Git operation on the current checkout's `.git` directory, request the available elevated access with a clear explanation of the operation and scope. Treat sandbox access separately from remote repository permissions; do not hard-code paths or authorization that belong to another checkout.
- Before pushing, fetch the configured remote and integrate its latest `main` into the current task branch. Resolve divergence or conflicts while preserving unrelated work, then review the final diff before pushing.
- After a successful push, report the commit and remote branch. If access, credentials, network, or a required approval blocks a commit or push, stop at the permitted point and report the specific blocker. Do not bypass the restriction or retry through another route after a rejection.

## Shared memory practice

At the end of substantive work that adds durable project or workflow context, update the relevant `.agents/{projectname}-memories.md` file. Keep dated entries in reverse chronological order, separate undated current context from dated memories, preserve provenance and uncertainty, and link to authoritative records instead of copying their detail. Omit ephemeral exchanges and secrets.

## Effort and model guidance

Match effort to the task. Use a light approach for routine work and verify key details for complex, ambiguous, or high-stakes work. Recommend a different model when it would materially improve the work, but do not claim to have switched models unless the application confirms it.

## Text encoding and line endings

- Read and write text files as UTF-8 explicitly. On Windows, avoid PowerShell's default-encoding `Get-Content`/`Set-Content` pipelines for non-ASCII files; use .NET APIs with UTF-8 or another project-managed tool with an explicit encoding.
- Keep text files at LF line endings, following `.editorconfig` and `.gitattributes`. Windows batch files may use CRLF where required by their toolchain; preserve binary files and their line endings.
- End text files with a newline, as required by `.editorconfig`'s `insert_final_newline` setting.
- Avoid file-wide encoding or line-ending conversions unless required. After editing non-ASCII text, read it back and check for mojibake, replacement characters, and unintended control characters.
- Do not introduce line-ending-only churn.

## KiCad schematic standard

- Apply the common [KiCad schematic hierarchy and reuse standard](https://github.com/PhilipMcGaw/labbook/blob/main/.agents/kicad_schematic_standard.md) to all Buoy schematic work. The project-specific implementation conventions and phase gates are in `.agents/Common PCB KiCAD.md`.

## Software engineering standard

- Apply the common ERSES baseline in the Labbook repository: [ERSES v1.0](https://github.com/PhilipMcGaw/labbook/blob/main/.agents/engineering_software_standard.md). Apply it to all new and materially changed software in this repository. Existing code is grandfathered: refactor only when the code is edited or when extraction into a reusable external file materially improves reuse or maintainability. Do not perform wholesale legacy refactoring solely for compliance. Add Buoy-specific requirements here or in a focused `.agents/` file; do not weaken the common baseline without recording a justified deviation.
