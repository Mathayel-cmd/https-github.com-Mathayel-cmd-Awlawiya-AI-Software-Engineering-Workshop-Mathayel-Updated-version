# Awlawiya | Software Engineering Practices for AI Systems

**Start with one notebook. Finish with a verified model service.** You will build a FastAPI API, run it with Docker Compose, and use GitHub Actions to publish and check the same project. This is a three-day workshop for learners who know basic Python. No fixed class hours, no separate capstone, no model keys or GPU.

[Open the student site and slide decks](https://almiyead-rgb.github.io/awlawiya-ai-software-workshop/) · [Create your own learner repository](https://github.com/almiyead-rgb/awlawiya-ai-software-workshop/generate)

## 1. Set up once

1. Get the instructor's workshop repository. Use **Use this template → Create a new repository** if offered, or create a repository from the full starter package with your instructor. Use a **private** learner repository unless you have permission to publish.
2. In your repository, create `workshop/<your-id>` from `main`. Enable GitHub Actions if necessary. Ask the instructor how to grant review access privately. Never use the instructor's branch for your commits.
3. Open `notebooks/Awlawiya.ipynb` in Colab, then choose **File → Save a copy in Drive** once. Upload the file from the starter package if the GitHub viewer cannot open a private notebook. Keep that one Drive copy for all three days. Run the Setup cell.
4. Before class, save the untouched notebook to your branch, path `notebooks/Awlawiya.ipynb`, using **File → Save a copy in GitHub**. Approve the official Colab integration only if your account permits it. Verify the commit and green Actions run. This checks Colab, GitHub access, and the Day 1 Python environment.
5. The instructor should independently test a learner-equivalent run of Docker, publishing, and reviewer package access. If student accounts cannot publish a package, arrange a permitted training repository before Day 3. Do not make a private repository public to fix a permission problem.

[Open the notebook file](notebooks/Awlawiya.ipynb) · [Colab starter](https://colab.research.google.com/github/almiyead-rgb/awlawiya-ai-software-workshop/blob/main/notebooks/Awlawiya.ipynb) · [Workshop page source](docs/index.html)

## 2. Build and verify

| Stage | Work in the same notebook | You're ready to move on when… |
|---|---|---|
| **Day 1** | D1.A contract, D1.B architecture/settings, D1.C unit and integration tests | Your valid request scores, invalid data returns 422, and the Day 1 check is green. |
| **Day 2** | D2.A Dockerfile, D2.B Compose readiness, D2.C real model behavior | Compose reports both prediction classes and invalid input=422 over HTTP. |
| **Day 3** | D3.A failed and repaired CI, D3.B review, D3.C verified release | Staging passes after pulling the published digest in a fresh runner. |

Read the [course plan](COURSE_PLAN.md), [slide outline and lab map](docs/slides.txt), the [reference results](RUN_RESULTS.md), [daily glossary](GLOSSARY.md), [review and submission checklist](SUBMISSION.md), and [fix common issues](TROUBLESHOOTING.md).

## 3. Save once per checkpoint (or more often)

- **Ctrl+S** saves your current file to Drive. **File → Save a copy in GitHub** writes your snapshot and commit to the same branch and path. No command line or manual Git credential is required for this route. Verify the commit in GitHub and wait for its Actions result.
- If you specifically want Drive saves to be committed without opening the GitHub menu each time, see [optional autosync](SYNC.md). It snapshots source/Markdown periodically, not instantly, and omits execution outputs. It is not on by default and is not required for grading. Don't run the two writers together.
- If OAuth is restricted, use **File → Download → Download .ipynb**, then replace the same notebook file on your workshop branch through GitHub and commit. Keep the Drive copy as the source of truth.
- At each session, reopen your **Drive copy**, run Setup, then run the file cells through the current day. Update the `STAGE` marker at the relevant checkpoint. Project code in scratch cells or runtime-only files is not transferred.

## Why Colab and GitHub Actions?

The notebook is your editable source. Actions extracts only literal, marked project files, not arbitrary notebook execution cells. It exercises the real Python app, Docker and Compose, and publishes/pulls the final image. The artifact from a green run contains the generated multi-file service; you do not have to manually copy every Python file to GitHub. The source notebook already contains future-day scaffolding; the milestone marker controls which files and checks are active.

## Course alignment and sources

The Academy's [AE-204](https://sdaiaacademy.github.io/ae-204/) provides the workshop practice of identifying a change, implementing it, checking acceptance evidence, and reviewing it before merge. This original workshop is not the AE-204 syllabus and does not reproduce Academy lab materials. The mock support domain and data are synthetic.

[FastAPI lifecycle testing](https://fastapi.tiangolo.com/advanced/testing-events/) · [Compose readiness](https://docs.docker.com/compose/how-tos/startup-order/) · [GitHub Actions image publication](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images) · [Colab FAQ](https://research.google.com/colaboratory/faq.html)
