# Kane Exploration: Ecommerce Playground

Runs a Kane Exploration with `kane-cli` against https://ecommerce-playground.lambdatest.io/. AI-driven browsers map the site's screens and flows, then report broken links, console and network errors, slow pages and accessibility issues.

Full walkthrough: [Kane CLI Exploration: Ecommerce Playground](https://claude.ai/artifact/Ngmu7E7G5ErEZtQjQGwZ8G)

## Prerequisites

- kane-cli 0.10.14 or later (`npm i -g @testmuai/kane-cli`)
- Signed in to LambdaTest (`kane-cli whoami`) with credits available (`kane-cli balance`)

## The three IDs

They are nested: a project holds one exploration, and an exploration holds many runs.

| ID | What it identifies |
| --- | --- |
| `01M8Y9FG30MX6WDBF78MS0PJV0` | The **Test Manager project**, "Ecommerce Playground Exploration" |
| `01a23ca1-f961-7b82-9022-591b72731b7e` | The **exploration** in that project: map, findings, context settings. One per project. |
| `01a23ca1-f985-729e-994a-d4be02ee0132` | **Run 1**. Each new `explore run` adds a run ID under the same exploration. |

`explore context`, `explore sessions` and `explore delete` need the exploration ID. `explore run` and `explore view` accept the project ID. The session summary and `kane-cli explore list` show the exploration ID.

## Quick start

1. Create the project (one time only; already done):

   ```bash
   kane-cli projects create "Ecommerce Playground Exploration" --description "Kane Exploration of ecommerce-playground.lambdatest.io"
   ```

2. Start the first run:

   ```bash
   kane-cli explore run --project 01M8Y9FG30MX6WDBF78MS0PJV0 --url https://ecommerce-playground.lambdatest.io/ --name "Ecommerce Playground" --prompt "Explore the storefront. Look for broken links, console and network errors, and slow pages." --policy read_only --max-leases 15 --max-parallel 2
   ```

   Check the settings on the review screen, then choose **Launch on HyperExecute**:

   ![The typed command and the review screen](images/run1-review-screen.png)

3. Watch progress:

   ```bash
   kane-cli explore sessions 01a23ca1-f961-7b82-9022-591b72731b7e
   ```

   The same progress shows in Test Manager: queued, machine assigned, starting agents, then opening the site. With `--max-parallel 2`, two agents (K1 and K2) explore at once.

   ![Test Manager run overview while starting](images/run1-test-manager-starting.png)

   ![Two agents exploring](images/run1-two-agents-exploring.png)

   The run ends when it uses its lease budget (`budget_leases`). This is normal, not an error. Work already in progress finishes, so it can end slightly over the limit (19 leases for `--max-leases 15`). It prints a session summary:

   ![Session summary of Run 1](images/run1-session-summary.png)

   The end line also says "section 'storefront' not found … explored the whole app": kane-cli 0.10.14 reads "the storefront" as an area name, finds none, and explores the whole app, as intended.

   **Use cases and test cases come from background jobs.** Assurance context (on by default) runs separate `kane-assurance` jobs on HyperExecute: one during the run from a map snapshot ("checkpoint · cut 7"), and one after the run ends ("run end"). Only one runs at a time. Each job creates use cases and their test cases. Check progress with:

   ```bash
   kane-cli explore context status 01a23ca1-f961-7b82-9022-591b72731b7e
   ```

   A **running job** or **pending cut** means it is still working; **Last job** shows the result of the newest finished job.

   | Job | HyperExecute | Took | Use cases | Test cases | Credits |
   | --- | --- | --- | --- | --- | --- |
   | Checkpoint, cut 7 | #87177 | 12 min 10 s | 8 added | 15 | 148 |
   | Run end | #87178 | about 12 min | 4 added, 7 updated | 7 | 298 |
   | **Total** | | | **12** | **22** | **446** |

   That is about 9 times the 49 credits of the exploration itself. Use `--no-context` for quick test runs.

   ![HyperExecute jobs for Run 1](images/run1-hyperexecute-three-jobs.png)

4. View the map and findings at http://127.0.0.1:7420:

   ```bash
   kane-cli explore view --project 01M8Y9FG30MX6WDBF78MS0PJV0
   ```

   The viewer runs only while this command runs: keep the terminal open, and press Ctrl+C to stop. If port 7420 is taken, add `--port 7430`. Test Manager's Graph tab shows the same map:

   ![Graph after Run 1](images/run1-graph.png)

5. Extend the exploration later (no `--url` or `--name` needed; always pass `--policy read_only` again, since the default is `mutating`):

   ```bash
   kane-cli explore run --project 01M8Y9FG30MX6WDBF78MS0PJV0 --prompt "Explore the storefront. Look for broken links, console and network errors, and slow pages." --policy read_only --max-leases 40 --max-parallel 2
   ```

   A logged-in run of My account is the next part of the walkthrough and is still being worked out. It needs `--policy mutating`: a read-only run blocks the login form from submitting.

## Notes

- This walkthrough was re-run from a fresh project on 2026-12-03; the first project was deleted after many failed and test runs.
- One project holds one exploration of one URL. A different `--url` is refused.
- `--name` is set only on the first run.
- Use kane-cli 0.10.14 or later. On 0.10.13, any prompt naming an area failed with `focus_unknown`.
- Keep the first prompt open ("Explore the storefront"). Naming several pages failed with `focus_unknown`.
- With `--policy read_only`, forms (including the login) are checked but never submitted.
- Assurance context (on by default) writes use cases and test cases into Test Manager, and `explore delete` does not remove them. Use `--no-context` for throwaway runs.
- Pass `--project` on every command, so your profile's default project stays unchanged.

## Run log

| Date | Run | Scope | Result |
| --- | --- | --- | --- |
| 2026-12-03 | 1 (`01a23ca1-f985-729e-994a-d4be02ee0132`) | Whole storefront (read-only, 15 leases, 2 agents) | Complete (budget). 6 min 13 s, 19 leases, 5 screens, 9 flows, 23 findings, 49 credits. Assurance context: 12 use cases, 22 test cases, ~446 credits |
