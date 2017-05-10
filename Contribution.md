Hydrosig is an open-source project, which means, that you can contribute to it if you wish. Every contribution is appreciated, be it a bug-report, a fix, personal opinion, suggestion or anything that you think will help the development of the library. There are two main ways you can contribute to the project: 
- Issues
- Pull-requests

## Issues
Issues are used to track todos, bugs, feature requests, and more. As issues are created, they’ll appear in a searchable and filterable list. To add an issue, navigate to the main page of the repository, and on the top of the page, click the [Issues](https://github.com/Peterskhan/hydrosig/issues) tab. 

At the top right corner, click the _New Issue_ button. Here you can give your issue a title and in the comment section, you can provide a detailed description. At the right side, you can also add assignees, labels, projects and milestones associated with your issue. These features allow you to finely categorize what kind of issue you are creating. When you're done editing, click the _Submit new issue_ button.

Congratulations, you have created an issue! You can track the status of your newly submitted issue at the Issues page, as other people make comments or reactions to it. Make sure to check out this excellent [official Github tutorial](https://guides.github.com/features/issues) about Issues.

## Pull-requests
Another way to make contribution is to fork the Hydrosig repository, add your changes, then send a pull-request to the original project. If you navigate to the main page of the repository, in the upper right corner, click the _"Fork"_ button. This will create a copy of the repository in your own Github account. Once you have forked the repository to your own account, you can clone it, to have the files on your computer. If you are not familiar with cloning a repository, check out the [Getting the sources](Getting-the-sources) page. Make sure to clone your own forked repository, not the original one. 

Once you have a local copy of the original Hydrosig repository, you want to set the _upstream_ to be able to fetch the changes of the official sources while you are working on your own modifications. You will need Git-Bash configured to make these changes. To set the upstream you can use:
```
git remote add upstream https://github.com/Peterskhan/hydrosig.git
```
After you have synchronised your work with the official repository, you can get the latest changes by typing:
```
git fetch upstream
git checkout master
git merge upstream/master
```
When you feel that your changes are ready to be contributed, commit and push your work to your own Github repository, then go to the main page of Hydrosig. On the top of the page click at the [Pull requests](https://github.com/Peterskhan/hydrosig/pulls) tab. At the upper right corner click the _"New pull request"_ button. There, you need use the _"compare across forks"_ option, select the appropriate branch of your forked repository and the master branch of the original. When you're finished, click the _"Create pull request"_ button, and you're done. When your work is checked out and accepted, the changes will be merged into the original project.

If you want to know more about forking repositories, and creating pull requests, you should read the official Github articles:
- [Forking repositories](https://help.github.com/articles/fork-a-repo)
- [Creating pull requests](https://help.github.com/articles/creating-a-pull-request-from-a-fork)

## Contact
If you want to share your opinions personally with the author, you can [send an e-mail](mailto:peterskhan1997@gmail.com).
Please indicate, that you're writing about Hydrosig by prefixing the e-mail's subject with the **[HYDROSIG]** tag.

