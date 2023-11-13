# First Contribution

This sections aims to guide beginners make their first contribution to the Chameleon Website project. 

You would first need to create a GitHub account, to contribute to this repo. If you do not have git installed on your machine, [install it.](https://git-scm.com/downloads)

## Setting up Git locally

Now that you have installed Git, you would need to configure Git with GitHub.

- [Set your username in Git](https://docs.github.com/en/get-started/getting-started-with-git/setting-your-username-in-git) 
- [Set your email address in Git](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address#setting-your-commit-email-address-in-git)

## Forking repository

Fork this repo by clicking on the fork button on the top of this page. This will create a copy of this repository in your account.

![Screenshot 2023-11-13 at 3 11 49 pm](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/03f11aea-9bba-40d4-b11c-b7b003fff1ea)

## Clone the repository

Now clone the forked repository to your machine. Go to your GitHub account, open the forked repository, click on the code button and then click the _copy to clipboard_ icon.

![Screenshot 2023-11-13 at 3 36 14 pm](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/4947adce-2c37-4f39-9560-43b2bb5b1e4b)

![Screenshot 2023-11-13 at 3 48 51 pm](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/4de50cdb-0cc0-46dc-bae2-e2873950b362)

Open a terminal and run the following git command:

```bash
git clone "url you just copied"
```
## Create a branch

Change to the repository directory on your computer (if you are not already there):

```bash
cd Chameleon-Website
```
Now create a branch using the `git branch` command (The standard naming convention for naming branches in the project is your name): 
```bash
git branch your-new-branch-name
```
For example:

```bash
git branch mukundnivas
```

Switch to the branch you have now created with `git checkout` command:
```bash
git checkout your-new-branch-name
```

For example:

```bash
git checkout mukundnivas
```

## Make changes and committing changes

Now make the necessary changes to code base in your preferred IDE. 


<img align="right" width="450" src="https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/7014f9f4-601f-482e-a63f-fe22ac80acdb" alt="git status](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/7014f9f4-601f-482e-a63f-fe22ac80acdb" />

If you go to the project directory and execute the command `git status`, you'll see there are changes and it also mentions the branch you are on.

Add those changes to the branch you just created using the `git add` command:

```bash
git add .
```

Now commit those changes using the `git commit` command:

```bash
git commit -m "description"
```

replacing `description` with your some description in relation to your changes made in this commit.

## Pushing changes to GitHub

Push your changes using the command `git push`:

```bash
git push -u origin your-branch-name
```

replacing `your-branch-name` with the name of the branch you created earlier.

<details>
<summary> <strong>If you get any errors while pushing, click here:</strong> </summary>

- ### Current branch is behind Error
     
```bash
Pushing to git@github.com:test-project/test-repo.git
To git@github.com:test-project/test-repo.git
  ! [rejected]        master -> master (non-fast-forward)
error: failed to push some refs to 'git@github.com:test-project/test-repo.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Merge the remote changes (e.g. 'git pull')
hint: before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

“the tip of your current branch is behind its remote counterpart” means that there have been changes on the remote branch that you don’t have locally.

The error message here is because someone else has made changes to the remote branch since you last synchronized your local branch with it. Git is designed to prevent you from accidentally overwriting someone else's work.

How to fix the problem:

- Pull the Latest Changes: Before pushing your changes, it's essential to ensure your local branch is up-to-date with the remote branch. You can do this by running `git pull origin your-branch-name`. Replace `your-branch-name` with the name of your branch.

- Resolve Conflicts.

- Push Your Changes: After you've pulled the latest changes and resolved any conflicts, you can push your changes to GitHub using `git push origin branch-name`.
</details>

## Submit your changes for review

If you go to your forked repository of Chameleon Website on GitHub, you'll see a `Compare & pull request` button. Click on that button.

![Screenshot 2023-11-13 at 8 54 21 pm](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/e66d1a04-fb6b-4b47-8d35-b5e5706edf1e)

Now provide description in relation to the changes being made and submit the pull request.
![Screenshot 2023-11-13 at 8 57 34 pm](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/d7784a9b-f338-452a-a56b-c853aec153be)

You have now created a Pull Request on the Chameleon Website's repo. A member from the Chameleon Website Leadership team would be reviewing the code and merging if successful.

![Screenshot 2023-11-13 at 9 02 20 pm](https://github.com/Chameleon-company/Chameleon-Website/assets/54379338/56d8009d-15cd-4cd7-87a9-c199c17746ee)



