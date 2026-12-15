# Submit your finished project

## Daily commits

- Day 1: `STAGE = 1` → save to GitHub → Python tests green. Suggested message: `Day 1: build the model API`.
- Day 2: `STAGE = 2` → save to GitHub → Python tests and Docker Compose smoke green. Keep the evidence URL.
- Day 3: `STAGE = 3` → make the controlled threshold regression → save and capture a red run → repair → review → save and capture green. Do not alter a test to hide the failure.

For the branch name use `workshop/<your-id>` with letters, digits, underscores, or hyphens. Check the commit hash on each run. The same notebook path is used every day: `notebooks/Awlawiya.ipynb`.

## End-of-workshop handoff

1. Ensure the PR has review evidence, including a concrete comment and your response. Record it in the notebook's `REVIEW.md` file cell. Merge after green only. GitHub only enforces this automatically where branch protection is supported and set up.
2. Wait for the verified commit on `main`. Create a release using a **new** version tag (for example `v1.0.0`) targeting that exact commit. Never re-use or move a release tag to hide a failure.
3. Open the tag's Actions run. Verify both **Publish the checked image** and **Run published image in temporary staging**. Copy the source commit, image reference with `@sha256:…`, and the staging job link. This is not a live production URL.
4. Submit one set of links: your repository and notebook, the reviewed PR, red and repaired runs, GitHub release, staging evidence, package and digest, and the run containing the stage 3 artifact. Download and retain the artifact because Actions retention is finite. If package access is private, explicitly grant the instructor read access where permitted.
5. In two sentences explain one engineering choice and one limitation before deploying to production.

## Acceptance checklist (no separate assignment)

| Goal | Evidence |
|---|---|
| REST | Valid 200, invalid 422, degraded 503, OpenAPI contract |
| Docker and Compose | Build logs plus real HTTP smoke |
| Unit, integration, model behavior | Test reports with threshold, contract and fixed prediction cases |
| CI/CD | Red and repaired commit checks, published digest verified in staging |
| Architecture and settings | Independent prediction rule, JSON adapter, configurable model path |
| Code quality | Review comment and Ruff, mypy and pytest results |
| Final service | Same notebook and reproducible project artifact, with one release |

## Check reviewer access before submitting

- Check that your instructor can open the final notebook, reviewed PR and Actions runs, and download `awlawiya-stage-3`. If your repository or package is private, your own login does not prove the reviewer has access. Use the access route your instructor approves; do not make your project public or upgrade your plan to fix access. [GitHub artifact download requirements](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)
- If the instructor approves an offline handoff, submit one evidence ZIP through the approved channel: the final notebook, README, ARCHITECTURE.md, downloaded Stage 3 artifact, and relevant test and smoke logs with their commit SHA. Include the same handoff form. Remove secrets or personal data. A ZIP helps the instructor review your work; it does not prove a registry publish or a hosted staging run.
- If your own release is blocked, report the actual outcome. For example: `Release: v1.0.0; Publish: blocked (registry permission); Digest: not produced; Staging: not run; My workflow: <run URL>.` If the instructor provides a separate demonstration, label it as instructor evidence, not your release.

## Copyable handoff

Fill in your own links. Submit one handoff in the channel your instructor announces. Keep access private unless your instructor has explicitly allowed publication.

```text
Name or learner ID:
My GitHub repository:
Final main commit SHA:
Final notebook:
README:
ARCHITECTURE.md:
Reviewed pull request:
Expected red Actions run:
Repaired green Actions run:
Release and tag (include a blocker and your run URL if applicable):
Staging run and HTTP smoke result:
Exact GHCR image reference with @sha256:
Actions run containing awlawiya-stage-3:
One engineering decision:
One limitation before production:
```
