## 1. Introduction
This wiki page provides a step-by-step guide on how to create a Pull Request, open an Issue, and perform common Git operations.

## 2. Opening an Issue
### Step 1: Navigate to the Repository
1. Go to the repository where you want to open an Issue on GitHub.
### Step 2: Click on "Issues"
1. Click on the "Issues" tab in the repository's menu.
### Step 3: Create a New Issue
1. Click the "New Issue" button.
![스크린샷 2023-11-15 오후 10 15 31](https://github.com/YourMoneyMyMoney/ymmm_ui/assets/50673489/15e6c3e3-77a8-48fd-a47a-676bcb8e3b7f)
2. Select the issue type.
![스크린샷 2023-11-15 오후 10 16 27](https://github.com/YourMoneyMyMoney/ymmm_ui/assets/50673489/890c8e45-3dee-44cf-857b-b33bd3f69c4f)
3. Fill in the Issue title and description.
![스크린샷 2023-11-15 오후 10 16 52](https://github.com/YourMoneyMyMoney/ymmm_ui/assets/50673489/ccd68295-0967-4aca-b1a1-7f1fd0ab4f83)
4. Optionally, assign the Issue to someone, and label it.
5. Click "Submit new issue."

## 3. Creating a Pull Request (PR)
### Step 1: Fork the Repository
1. Navigate to the repository you want to contribute to on GitHub.
2. Click the "Fork" button in the top right corner to create a copy of the repository under your GitHub account.
### Step 2: Clone Your Fork
1. Copy the URL of your forked repository.
2. Open your terminal and use the git clone command to clone the repository to your local machine.
```
git clone https://github.com/YourMoneyMyMoney/ymmm_ui.git
```
### Step 3: Create a New Branch
1. Use the git checkout -b command to create and switch to a new branch for your changes.
```
git checkout -b feature-branch
```
### Step 4: Make Your Changes
1. Make the necessary code changes in your local branch.
### Step 5: Commit Your Changes
1. Use the git add and git commit commands to stage and commit your changes.
```
git add .
git commit -m "Description of your changes"
```
### Step 6: Push Your Changes
1. Push your branch to your forked repository on GitHub.
```
git push origin feature-branch
```
### Step 7: Create a Pull Request
1. Visit the original repository on GitHub.
2. Click the "New Pull Request" button.
![스크린샷 2023-11-15 오후 10 19 35](https://github.com/YourMoneyMyMoney/ymmm_ui/assets/50673489/3d5d626c-93a5-4227-bd8b-02e28e73899a)
3. Select your branch and provide a title and description for your Pull Request.
![스크린샷 2023-11-15 오후 10 21 05](https://github.com/YourMoneyMyMoney/ymmm_ui/assets/50673489/093075e0-2ec6-41fc-8d2e-360e6d96ca4e)
4. Review your changes and click "Create Pull Request."

## 4. Common Git Commands
Here are some common Git commands you might find useful:

* git status: Check the status of your working directory.
* git pull: Fetch changes from the remote repository and merge them into your local branch.
* git branch: List all branches in your local repository.
* git checkout: Switch to another branch.
* git merge: Merge changes from one branch into another.
* git fetch: Fetch changes from the remote repository without merging.
* git remote: List remote repositories connected to your local repository.
* git log: View commit history.

## 5. Conclusion
Understanding how to create Pull Requests, open Issues, and use common Git commands is essential for effective collaboration in software development. By following the steps outlined in this wiki page, you can contribute to projects and manage code changes with confidence.