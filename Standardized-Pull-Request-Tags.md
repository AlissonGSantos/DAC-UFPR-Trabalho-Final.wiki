**Always use the project's existing PR template** when opening pull requests. Follow these conventions to maintain consistency with commit history and improve collaboration.

---

### PR Tags and Usage
Use **UPPERCASE** tags in square brackets (`[TAG]`) followed by a space to categorize pull requests. Match the principal commit's tag (e.g., a PR containing `feat` commits uses (`[FEAT]`) ).  

| Tag         | Description                                                                 |
|-------------|-----------------------------------------------------------------------------|
| **[WIP]**   | Draft PR for incomplete/work-in-progress changes.                          |
| **[FIX]**   | PR addressing bug fixes or corrections.                                    |
| **[CHORE]** | PR for maintenance, configurations, or non-functional updates.             |
| **[FEAT]**  | PR introducing new features or major functionality.                        |
| **[DOCS]**  | PR focused on documentation changes.                                       |
| **[STYLE]** | PR containing code formatting/styling-only changes.                        |
| **[REFACTOR]**| PR with code restructuring/optimization (no behavior changes).           |
| **[TEST]**  | PR adding/updating test coverage.                                          |

---

### PR Rules

1. Consistency with commits: Always mirror your PR's scope/tag in its constituent commits.
2. Tag alignment: PR tag must match the primary commit's tag (e.g., 3 fix commits → [FIX]).
3. Imperative mood: Use "Add", "Fix", or "Update" (not "Added" or "Fixes").
4. English only: All titles/descriptions in English.
5. WIP Handling
    - Hybrid tags: Use [WIP] only in combination with the primary functional tag using a slash (/):
    - Format: [WIP/TAG] (e.g., [WIP/FEAT], [WIP/FIX])
    - When to use:
       - PR is a draft targeting a specific category (e.g., [WIP/FEAT] for unfinished features).
       - PR is partially complete (e.g., 60% implemented) but needs early review.
    - Transitioning:
       - Replace [WIP/TAG] with [TAG] once the PR is fully ready (e.g., [WIP/FEAT] → [FEAT]).
       - Update the title/description to reflect final changes.
   - Never use:
       - Non-WIP hybrid tags (e.g., [FEAT/FIX]).
6. Issue linking: Reference issues with formats:
   - Closes #X (for direct fixes)
   - Related to #Y (for tangential connections)

---

### Examples of PR Titles  
```
 - [WIP] Draft payment gateway integration
 - [WIP/FEAT] Add user profile export button ()  
 - [FIX] Resolve profile loader null exceptions
 - [CHORE] Update AWS deployment configuration
 - [FEAT] Implement dark mode toggle
 - [DOCS] Revise API documentation
 - [STYLE] Standardize indentation in search module
 - [REFACTOR] Migrate settings UI to React hooks
 - [TEST] Add checkout flow E2E tests
```