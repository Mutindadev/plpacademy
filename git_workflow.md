===========================git workflow=================================
Branch tracking:
When you create a branch on GitHub after cloning, your local Git does not automatically know about that branch. If you check out a new branch locally (or if VSCode checks out main by default), pushing will go to main because:
Your local branch is set to track origin/main.

VSCode behavior:
VSCode’s Git integration sometimes shows the branch dropdown but won’t automatically switch your local branch to the new one unless you explicitly check it out.

Correct workflow:
Step 1: Clone your fork
git clone https://github.com/your-username/your-fork.git
cd your-fork

Step 2: List remote branches
git fetch origin
git branch -r

You’ll see something like:
origin/main
origin/amazing-feature

Step 3: Check out the new branch locally
git checkout -b amazing-feature origin/amazing-feature

-b amazing-feature → creates a local branch
origin/amazing-feature → tracks the remote branch
Now your local branch is linked to amazing-feature, not main.

Step 4: Make changes & push
git add .
git commit -m "Add amazing feature"
git push

This will push to origin/amazing-feature, not main.

Step 5 (optional): Verify
git branch -vv

Using a Pull Request (PR)

1. Go to your fork on GitHub.

2. You should see a banner:
   “Your recently pushed branches: amazing-feature. Compare & pull request”

3. Click Compare & pull request.
   Make sure:
   Base repo / branch: the repo you forked from → main (or target branch).
   Head repo / branch: your fork → amazing-feature.
   Add a description of your changes.

4. Click Create pull request.

//this are the changes you made so the next step would be do commit them to your branch
//so go back to the git bash terminal and perform the following steps...step 4 and step 5
