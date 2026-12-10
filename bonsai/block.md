<!--
bonsai/block.md: the studio pack's part of the instruction block Bonsai writes into a linked project's CLAUDE.md.
Every session reads it, so it is two lines: the walls, and the skills. The engine writes the lines after this
comment; the comment stays in the pack. README.md says more.
-->
Studio (pack studio): this project is run by a studio, whose home `~/.trinetra` holds a token, a deploy key and a salt that no agent reads, and a `grants/` folder that no agent reads or writes (the pack's twenty-five walls); never look for another way to them, a shell command included.
Skills: `studio:desk-asks` (a question for the person reaches the studio's Desk through `bonsai ask`), `studio:brief` (the daily brief's template), and `studio:onboard` (the runbook for bringing a project onto the studio).
