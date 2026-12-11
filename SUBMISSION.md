# How to hand in the week 5 Challenge

Your fork is your hand-in. The grader reads only the files in it, at the commit your link names.

## 1. Fork this repository and open it in Databricks (before you start)

Why: your fork is your own copy on GitHub. You work in it, push to it and hand in a link to it.

1. Open [GitRollTraining/Challenge-5-week-5-irs-bpa-to6](https://github.com/GitRollTraining/Challenge-5-week-5-irs-bpa-to6). Click **Fork**, then **Create a new fork**. Choose your own account, keep the `main` branch, and click **Create fork**.
   If you already forked it, open your fork and click **Sync fork**, then **Update branch**, instead.
2. In Databricks, open **Workspace**, go to your own user folder, then **Create**, then **Git folder**. Paste your fork's address (`https://github.com/<your account>/Challenge-5-week-5-irs-bpa-to6`), choose GitHub and click **Create Git folder**. Check that its branch is `main`.

You should see `challenge.ipynb`, `README.md` and this file at the top of the Git folder. If not, ask the trainer.

## 1b. Turn on session capture (if you use Codex)

Why: the course records your AI coding sessions with your code. The record isn't graded in this Challenge, but without this step nothing is recorded.

If you use Codex on the Workstation for any part, do this once, in a clone of your fork on the Workstation, before you start:

1. Run `entire version`. It prints a version. If it doesn't, ask the trainer to install Entire (the session-capture tool).
2. Run `entire enable --agent codex`. Then `entire status` says Entire is enabled.
3. Commit what it adds, then push from the Workstation, so your sessions travel with your code:

   ```bash
   git add .entire .codex
   git commit -m "Turn on session capture"
   git push
   ```

Work you do in Databricks itself isn't recorded this way. Before pushing from one place, pull the commits you pushed from the other (Databricks Git folder: branch name, then **Pull**; Workstation: `git pull`).

## 2. Push your work

1. In your Git folder, click the branch name.
2. Tick the files you changed or made: `scoring.py`, `test_scoring.py`, `contract.md`, `health.md`, `calls.json`, `comparison.csv`, `drift.json`, `readback.json`, `challenge.ipynb`.
3. Write a short message, such as "Week 5 Challenge", then **Commit & Push**.

If it says **No Git credential configured**: click **View / edit your Git credentials**, then **Add Git credential**, choose GitHub and **Link Git account**, sign in to GitHub and click **Authorize**. Come back and click **Commit & Push** again.

If it says **The link to your GitHub account does not have access** (likely on your first push, because this is a new fork):

1. In the red box, click the blue **here** in step 1. If GitHub asks which account, click **Continue** beside your own account.
2. Click **Configure** (or **Install**, if it shows that) beside your own account, not an organization. If GitHub asks you to confirm it's you, follow its steps.
3. Under **Repository access**, keep **Only select repositories**. Click **Select repositories**, add `Challenge-5-week-5-irs-bpa-to6`, and keep any repositories already listed. Click **Save**.
4. Come back to Databricks, close the red box, and click **Commit & Push** again. Your ticks and message are still there.

If you run cell 13 again after pushing, it rewrites `readback.json`: push again.

Check on GitHub that your fork shows the new commit.

## 3. Turn it in on Classroom

The grader reads only the link you attach, and only the commit that link names.

1. On your fork's GitHub page, click the commit count (such as "42 Commits"), then click your latest commit.
2. Copy the address from the browser's address bar. It looks like `https://github.com/<your account>/Challenge-5-week-5-irs-bpa-to6/commit/` followed by 40 letters and numbers. It must have `/commit/` in it, not `/tree/` or `/blob/`.
3. In the Classroom assignment, under **Your work**, click **Add or create**, then **Link**. Paste the address, then click **Add link**.
4. Click **Turn in**, then **Turn in** again to confirm.

If you push again after turning in: click **Unsubmit**, remove the old link (the **X** on its box), add the new commit's link the same way, and turn in again.
