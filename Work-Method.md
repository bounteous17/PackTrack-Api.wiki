## Contributing

If you want to contribute to this project and make it better, your help is very welcome. Contributing is also a great way to learn more about social coding, new technologies and their ecosystems and how to make constructive, helpful bug reports, feature requests and the noblest of all contributions: a good, clean pull request.

## Working with Git
When you want to help out with coding for the OpenTX project you will
have to deal with the git source control system. If you are not familiar with programming, you can see git as a kind of
database for source code. Each time a source file is changed, it is entered into the database and
used to build the programs. The old versions of the file are however kept intact and can be
retrieved again. Git is the mechanism that makes it possible to work together on the projects
without risking the integrity of the project each time a member changes a file.  

### Git forks
In Git lingo, a **fork** is simply a duplicate copy of a repository (project). When you create a fork you're making 
your very own copy of the entire project, to which you can do anything you want, unlike the main repository 
to which you would not have write access. Github makes it very easy to create a fork, 
and keep a link to the original repository it was created from to allow submitting work to it easily.  
On OpenTX we recommend new and/or inexperienced developers to initially create their own fork to work in. 
Eventually once they get used to the process and our coding conventions we will give them write access 
to the main repository.

### Git Branches  
It is possible to have many parallel development activities going on in the same project by using
git branches. You can see the branches as separate copies of all the documents in the project.  
When you work on a change, you should do so in a private branch which you create before you start
changing things. A document may be changed at the same time in two branches and at a later point be
combined again.   
Combining branches is called **merging** and is a very common git procedure.  
When you work with git, you change your files on your local machine and store them in your local git
repository. Saving a file to your local repository is called **committing**.  
When you are done you can upload your committed files to the github server by
**pushing** the files to the server. You keep committing and pushing until all the work is completed.
You then make a request for your working branch to be merged into the original project's repository. 
This is called making a **pull request**.

OpenTX may have multiple active branches at a given time, they are named per the matching major version (e.g. 2.1, 2.2).
Which is the recommended one to work in will change over time so needs to be discussed with the developers.

### How to make a pull request

- Create a personal fork of the project.
- Clone the fork on your local machine. Your remote repo on Github is called `origin`.
- Add the original repository as a remote called `upstream`.
- If you created your fork a while ago be sure to pull upstream changes into your local repository.
- Create a new branch to work on! Branch from `develop` if it exists, else from `master`.
- Implement or fix your feature, comment your code.
- Follow the code style of the project, including indentation.
- If the project has tests run them!
- Write or adapt tests as needed.
- Add or change the documentation as needed.
- Push your branch to your fork, the remote `origin`.
- From your fork open a pull request in the correct branch.
- Once the pull request is approved and merged you can pull the changes from `upstream` to your local repo and delete
your extra branch.