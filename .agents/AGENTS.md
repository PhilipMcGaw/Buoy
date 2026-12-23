# Agent rules

Before starting work, read this shared rules file and every project-specific agent rules file in .agents/ that applies to the task. Also read the matching project memory file when one exists, and consult other .agents/ files when their topic is relevant.

Keep shared rules in this file. Store rules for an individual project in `.agents/{projectname}.md` using a clear project name, and consult that file when work concerns the project. Keep project-specific rules out of this shared file. Store durable, project-specific context and decisions in `.agents/{projectname}-memories.md`; keep memories separate from rules and link to authoritative project records rather than duplicating their detail. All agent rule and memory files belong in `.agents/`. Within memory files, keep dated entries in reverse chronological order (newest first) and separate undated current context from dated entries.

## Software engineering standard

- The repository-local [Embedded and Robotic Software Engineering Standard (ERSES) v1.0](engineering_software_standard.md) is the authoritative software engineering baseline for this repository.
- Apply ERSES to all new and materially changed software, including Arduino C/C++ firmware. Apply the Power of 10 principles according to the software assurance class and the language profile; do not treat the C-specific rules as literal requirements for unrelated languages.
- Existing code is grandfathered. Refactor it only when edited, or when extracting it into an external file materially improves reuse or maintainability. Do not perform wholesale legacy refactoring solely for compliance.
- Project-specific firmware requirements may strengthen ERSES but MUST NOT silently weaken it. Record and justify any deviation and its compensating control.

## KiCad schematic standard

- Apply the common [KiCad schematic hierarchy and reuse standard](https://github.com/PhilipMcGaw/labbook/blob/main/.agents/kicad_schematic_standard.md) to all Buoy schematic work. The project-specific implementation conventions and phase gates are in `.agents/Common PCB KiCAD.md`.

## Repository working rules

- Keep project-specific agent rules and durable project memories in `.agents/`. Keep rules and memories separate.
- Before starting work, inspect the relevant project records and preserve established requirements, decisions, and phase gates.
- Distinguish confirmed requirements, proposals, assumptions, and unresolved decisions. Do not present a proposal as approved.
- Use British English in documentation. Keep technical identifiers, code, filenames, and upstream conventions intact.
- Use UTF-8 and LF line endings for text files, and end files with a newline.
