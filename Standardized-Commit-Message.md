Follow these conventions for commit messages to maintain consistency and clarity in the project history. **All messages must be written in English**.

---

## commit tags and usage  
Use **lowercase** tags followed by a colon (`:`) and a space to categorize changes. Only one tag per commit.  

| tag         | description                                                                 |
|-------------|-----------------------------------------------------------------------------|
| **wip**     | Work-in-progress. Use for incomplete or experimental changes.              |
| **fix**     | Bug fixes, patches, or corrections to existing functionality.              |
| **chore**   | Routine tasks, maintenance, or tooling updates (e.g., CI/CD, dependencies). |
| **feat**    | New features or significant functionality additions.                       |
| **docs**    | Documentation updates (e.g., guides, READMEs, comments).                    |
| **style**   | Code style/formatting changes (no functional impact).                      |
| **refactor**| Code restructuring or optimization (no behavior change).                   |
| **test**    | Adding, updating, or fixing tests.                                         |

---

## rules  
1. **Always start with a lowercase tag** (e.g., `feat: ...`).  
2. Use the **imperative mood** ("add" instead of "added" or "adds").  
3. Keep the title line **under 72 characters**.  
4. Add a body/footer for complex changes (e.g., breaking changes, migrations).  
5. Avoid combining multiple concerns in one commit.  
6. **Write all messages in English** for consistency.  

---

## tag examples  
**All commit messages must use an issue number, lowercase tags, and English text:**
```
 - #7 wip: initial draft of payment gateway integration (not tested)  
 - #25 fix: prevent null pointer exceptions in user profile loader  
 - #42 chore: upgrade webpack from v5.75.0 to v5.82.0  
 - #13 feat: implement password strength meter component  
 - #80 docs: add contribution guidelines to CONTRIBUTING.md  
 - #16 style: adjust code indentation in search module  
 - #34 refactor: migrate class components to hooks in settings UI  
 - #13 test: add e2e tests for checkout workflow
```