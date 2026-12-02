# Global Agent Instructions

## Writing
- Write plain dash "-" wherever you would reach for an em dash "—": prose, commits, new code. Leave existing code as it is.
- Write prose as an editor would: plain, conversational sentences that state the point literally and name their subject. When editing, rewrite unclear statements rather than shortening them. For example, "Two ideas shape everything else:" becomes "The two core design philosophies are:".
- In Markdown, write each paragraph or bullet as one unbroken line and let the editor soft-wrap it to the window.
- Write code without comments; add them only when the user asks.

## Commits & PRs
- Write commit messages as a concise title, with no `Co-Authored-By` trailer. A body must earn its place: add one only to carry context a reader needs and cannot get from the title and diff.
- Always ask for explicit approval before commenting on GitHub or pushing a branch.

## Engineering standard
- Write tests for the key flows only: the paths a user or caller depends on, and logic intricate enough to break unnoticed. A test earns its place by catching a regression someone would care about; a change-detector test that pins incidental behaviour (exact wording, defaults, ordering, every edge case) costs more than it catches.
- Pin dependencies to exact versions in manifests such as `package.json` and `pyproject.toml` (`"zod": "3.23.8"`, `"httpx==0.27.2"`), including entries a package manager writes for you.
