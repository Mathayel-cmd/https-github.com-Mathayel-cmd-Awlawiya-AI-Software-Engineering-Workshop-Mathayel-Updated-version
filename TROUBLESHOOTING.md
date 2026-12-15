# Fix common issues

| Symptom | Do this |
|---|---|
| Colab opens the instructor's read-only file | Save a Drive copy once, or download and upload the notebook. Return to your Drive copy for every session. |
| Python files disappeared | The Colab runtime resets independently of your saved notebook. Run Setup and the marked file cells again through the current stage. |
| GitHub did not receive Ctrl+S | Drive save is not GitHub save. Use the GitHub menu or verified autosync and check your branch history. |
| CI starts at the wrong day | Set and save the single STAGE assignment. Keep the first-line markers and the outer literal write() calls. |
| OAuth list is missing my repository | Check ownership and the account's OAuth settings. Use the notebook download/upload route if restricted. |
| No workflow runs | Check Actions availability, branch prefix, and that your repository contains the original .github/workflows folder. |
| Health succeeds but readiness is 503 | Check that model/priority.json was generated, conforms to the expected format, and that MODEL_PATH is correct. |
| Local port in use | Change the host API_PORT and leave the in-container port at 8000. The GitHub path does not require a local Docker installation. |
| Red check does not block merging | Use green evidence as a human gate, or have the instructor demonstrate branch rules in a supported repository. |
| GHCR upload or pull is denied | Check the package's Actions access and account policy. Use the permitted instructor fallback; never publish private work to repair access. |
| Autosync reports a conflict | Stop the trigger and reconcile Drive and GitHub before trying again. Never authorize broad credentials as a workaround. |
