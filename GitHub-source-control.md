# GitHub source control

In **0.4.0-rc.3**, open **File → Source Control** in a local workspace. Goblinator uses the Git installation, author identity, credential manager, and SSH configuration on your machine. For an existing checkout, the panel shows its repository root, active branch and push destination. Check these before committing, especially for an addon inside a larger repository.

## Start a repository

- **Existing checkout** — open the addon folder or its parent repository, open Source Control and choose **Refresh changes**. Review the workspace trust dialog before allowing Git to run.
- **Local addon with a GitHub repository** — open the development folder and choose **Initialize repository**. Enter the HTTPS or SSH URL of the GitHub repository you created, then choose **Connect GitHub origin**.
- **Existing GitHub project** — open an empty local folder, enter the repository URL and choose **Clone GitHub into empty folder**.

## Make and share a change

1. Save your Lua or XML edit and choose **Refresh changes**. Git reads the files on disk. For a tracked file, use **Diff** to inspect the working change.
2. Choose **Stage** next to each file to include. Check **Staged diff**, or use **Unstage** to take a file out of the commit.
3. Enter a commit message and choose **Commit staged changes**. Existing staged files from elsewhere in the same repository are included.
4. **Fetch origin** retrieves upstream changes. **Pull current branch** accepts a fast-forward. **Push current branch** publishes to origin and sets the upstream.

The packaged RC.3 **Push current branch** action was used to publish Goblinator's own preview branch to GitHub. The remote branch tip matched the intended commit.

If the local and remote branches have diverged, reconcile them with your usual Git tools. A protected branch may require a pull request. For an authentication error, check your Git credential manager or SSH setup.

[Preview source and qualification](https://github.com/scarecr0w12/Goblinator/blob/54c93cbc873801d6d8914d7e7e6d7c24d74d8a61/docs/windows-0.4.0-rc.3-qualification.md) · [Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
