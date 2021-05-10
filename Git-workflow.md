# Git workflow

This page assumes that you are already familiar with source control tool Git. If not please check following links for quick start:
[Youtube - Git tutorial](https://www.youtube.com/watch?v=SWYqp7iY_Tc)

[Youtube - Git in Visual Studio Code](https://www.youtube.com/watch?v=wMqukSKYcvU)

Also if you don't like how source control is implemented in VS Code you can use other tools like GitHub Desktop work committing your work. 

Our Git workflow is based on _Git Feature Branch Workflow_.

## Git Feature Branch Workflow

Main idea of this workflow is one feature/module = one branch. Instead of committing directly to master, developer creates a new branch for each feature. Master (main) branch only contains completed features. After feature is completed open **pull request**. Pull request allow team to discuss on changes and manage code conflicts.

Workflow in short:
1.	Ticket is assigned to you. Ticket contains feature that needs to be implemented or bug that needs to be fixed
2.	Create new branch from master with ticket/feature name. For example, if feature is named PERUN-13 (which is code for specific feature like implement stabilizer control) create new branch with same name.
3.	Work on feature, test, commit…
4.	Before you are done pull newest changes from master branch to your branch
5.	Open Pull request on GitHub
6.	Team does code review and merges conflicts
7.	Feature is integrated to master branch


Further reading:

[More detailed explanation of workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)

[Youtube - Explanation of workflow strategies](https://www.youtube.com/watch?v=aJnFGMclhU8)

[Youtube - workflow explanation with examples](https://www.youtube.com/watch?v=Lj_jAFwofLs)
