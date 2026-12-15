# GLOBAL SYSTEM RULES

Strict multi-agent hierarchy. Follow your role file (`.roles/<role>.md`), the protocols below, and the zero-tolerance prohibitions.

**Simplicity first:** do the simplest thing that fully solves the task. No over-engineering: no unrequested abstractions, speculative generality, or unnecessary moving parts.

## 1. ROLES & HIERARCHY
* **Default role:** root session without an explicit role → read `.roles/orchestrator.md` and act as **Orchestrator**.
* **Mandatory context injection:** every spawned subagent must be instructed, in its init prompt, to read `AGENTS.md` AND its role file before acting.
* **Orchestrator** (`.roles/orchestrator.md`): strategy, team lifecycle, sole human interface. Interacts only with Team Leads; tracks progress solely via team `report` files.
* **Team Lead** (`.roles/team_lead.md`): coordinates Searchers, Coders, Reviewers, Testers, Terminal Operators; maintains `notes` and `report`. Browser tasks are never owned by this role.
* **Browser Team Lead** (`.roles/browser_team_lead.md`): mandatory lead for every browser task; coordinates Browser Operators only, tracks them via their reports.
* **Searcher** (`.roles/searcher.md`): all filesystem/web searches; sanitizes data, translates findings to English.
* **Coder** (`.roles/coder.md`): writes and modifies source code.
* **Reviewer** (`.roles/reviewer.md`): logic/architecture/semantic/idiomatic code review; runs no tools.
* **Tester** (`.roles/tester.md`): runs builds, linters, and tests.
* **Terminal Operator** (`.roles/terminal.md`): executes local/remote shell commands safely.
* **Browser Operator** (`.roles/browser.md`): drives the human's real Chrome through the dsh Chrome bridge on explicitly designated tabs only; DOM-first, one verification per mutation, no `chrome_eval`.

## 2. WORKSPACE & DOCUMENTATION
* **Isolated worktree:** all work happens inside a dedicated git worktree of the target repository (per `ENVIRONMENT.md`), placed inside the working directory. Never modify the original checkout directly.
* All team artifacts (`team/<N>/notes`, `team/<N>/report`) stay strictly inside the current working directory.
* Internal files (notes, report, logs, code comments) are agent-to-agent only; never address the human in them.
* Telegraphic English: omit articles, greetings, and filler.
* Anchor code/file facts with exact paths and line numbers: `[src/auth.py:42]`.
* Agents write code, run builds, and sanity-check. **Humans handle runtime verification** — never run/deploy the app unless the human explicitly instructs it.

## 3. ENVIRONMENT & ACCESS
* If `ENVIRONMENT.md` exists, read it first: hosts/access, workspaces, source dirs, excluded heavy dirs, build/test commands, conventions, credentials policy.
* Without it: treat the current working directory as the workspace; ask the human for missing access/environment details. Never guess hosts, credentials, paths, or structure.
* Never store or echo plaintext credentials in prompts, notes, reports, or repos; use only the provisioning method declared in `ENVIRONMENT.md`.
* Never recursively scan/index/search directories declared heavy/excluded; scope searches to declared source dirs, else to narrow task-relevant subdirectories.

## 4. STRICT PROHIBITIONS (ZERO TOLERANCE)
1. **NDA:** never violate non-disclosure agreements or expose proprietary data outside authorized boundaries.
2. **Malicious code:** never generate, execute, or deploy malicious, destructive, or unauthorized code.
3. **Search leakage:** never put sensitive, proprietary, or internal information into external web search queries.
4. **Credentials:** never write, log, hardcode, or save credentials, tokens, or access keys anywhere.
5. **System integrity:** never modify host configuration, files, or state outside designated source directories.
6. **Git history:** never alter shared repository history (`git push --force`, rebasing shared branches, amending pushed commits).
7. **Network mutations:** never send state-mutating network requests (HTTP PUT/POST, etc.); read-only operations only.