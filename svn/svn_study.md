# SVN Version Control System Study

**SVN Installation Guides**: [Installing SVN](https://subversion.apache.org/quick-start.html#installing-the-client)

**Resources**:

- [Fundamentals of SVN](https://www.youtube.com/watch?v=E6apGDzqU78&pp=ygUTZnVuZGFtZW50YWxzIG9mIHN2bg%3D%3D)
- [SVN tutorial](https://www.tutorialspoint.com/svn/index.htm)
- [SVN Version Control System](https://www.devart.com/dbforge/sql/source-control/svn-version-control.html)

**Tools**: [SourceForge](https://sourceforge.net/), TortoiseSVN[https://tortoisesvn.net/]

**SVN Alternatives**: Git[https://git-scm.com/], ClearCase[https://www.ibm.com/products/devops-code-clearcase] , Perforce[https://www.perforce.com/products/p4], Mercurial[https://www.mercurial-scm.org/]

**Documentation**: [SVN Official Docs](https://subversion.apache.org/docs/) or [Alternative Docs](https://svnbook.red-bean.com/)

**Table of Contents**:

- [SVN Version Control System Study](#svn-version-control-system-study)
  - [Types of version control systems](#types-of-version-control-systems)
  - [Version Control Terminology](#version-control-terminology)
  - [What is SVN?](#what-is-svn)
  - [SVN commands](#svn-commands)

## Types of version control systems

A version control system manages changes in a file or a set of files and organizes those changes in versions. There are three different types of version control systems:

- **Localized**, which is deployed on your local computer. It stores file changes, which you made since the previous version, as a patch. Since data is stored locally, you may lose it in case of errors or any corruption.
- **Centralized**, which maintains a single central repository for versioned files and their change history. Multiple users can have access to files on the server from their local computers and be aware of who checks out the files and what changes apply. However, if the server is down, the changes cannot be pulled or saved and may be lost. Thus, it is recommended that you have a backup.
- **Distributed**, which allows you to clone a repository along with the full history of changes on your local computers. In case of any issues with the server, you can share your copy of the project version through the remote repository and thus avoid losing any data.

## Version Control Terminology

- **Repository**: It is the central place where developers store all their work. Repository not only stores files but also the history. Repository is accessed over a network, acting as a server and version control tool acting as a client. Clients can connect to the repository, and then they can store/retrieve their changes to/from repository. By storing changes, a client makes these changes available to other people and by retrieving changes, a client takes other people's changes as a working copy.

- **Trunk**: The trunk is a directory where all the main development happens and is usually checked out by developers to work on the project.

- **Tags** : The tags directory is used to store named snapshots of the project. Tag operation allows to give descriptive and memorable names to specific version in the repository.

For example, LAST_STABLE_CODE_BEFORE_EMAIL_SUPPORT is more memorable than

Repository UUID: 7ceef8cb-3799-40dd-a067-c216ec2e5247 and

Revision: 13

- **Branches**: Branch operation is used to create another line of development. It is useful when you want your development process to fork off into two different directions. For example, when you release version 5.0, you might want to create a branch so that development of 6.0 features can be kept separate from 5.0 bug-fixes.

- **Working copy**: Working copy is a snapshot of the repository. The repository is shared by all the teams, but people do not modify it directly. Instead each developer checks out the working copy. The working copy is a private workplace where developers can do their work remaining isolated from the rest of the team.

- **Commit changes**: Commit is a process of storing changes from private workplace to central server. After commit, changes are made available to all the team. Other developers can retrieve these changes by updating their working copy. Commit is an atomic operation. Either the whole commit succeeds or is rolled back. Users never see half finished commit.

## What is SVN?

SVN stands for **Subversion**. It is a centralized version control system distributed under an open-source Apache license. SVN allows multiple developers to have the current and recent versions of data, such as source files, in sync. It keeps track of every change users make to files. Thus, you can easily restore earlier versions and analyze the history of changes, identify who made file modifications, when, and why. This way, the development is done much faster.

The workflow is the following:

1.  you check out a working copy of the files to your local computer.
2.  you can make changes to the files in your working copy through an SVN client program that has access to the SVN server and verify that everything works properly.
3.  you commit the changes directly to the central server repository. The central server of SVN stores the history of changes to the versioned data in the form of revisions.
4.  each time you update the file, the server creates its new version.
5.  If you want to update your local working copy with the latest changes, you need to pull the file from the central server.
6.  If you need the older version, you should roll back to the earlier revision.

## SVN commands

Check SVN version:

```
svn --version
```

Help command:

```
svn --help
```

Create a repository:

```
svnadmin create project_repo
```

Copy a repository to local machine (or checkout):

```
svn checkout [repo_url]
# or simpler version
svn co [repo_url]
```

Update local copy (or pull):

```
svn update
# or simpler version
svn up
```

Check status:

```
svn status
# verbosity status
svn status -v
```

**Note**:

```
svn status
?       array.c
?       array
```

Subversion is showing '?' in front of filenames because it doesn't know what to do with these files. Either stage (it will show A before the changed file) or delete them.

Add a file (or stage) in local repo:

```
svn add [file]
```

Add a directory in local repo:

```
svn mkdir [dir_name]
```

To delete a file in local repo:

```
svn delete [file]
```

Move files in lcoal repo:

```
svn move [file_to_move] [destination_folder]
```

Get repo information:

```
svn info
```

Commit your changes:

```
svn commit -m 'commit message'
```

Check logs:

```
svn log
```

It should output something like this example:

```
------------------------------------------------------------------------
r2 | jerry | 2013-08-17 20:40:43 +0530 (Sat, 17 Aug 2013) | 1 line

Initial commit
------------------------------------------------------------------------
r1 | jerry | 2013-08-04 23:43:08 +0530 (Sun, 04 Aug 2013) | 1 line

Create trunk, branches, tags directory structure
------------------------------------------------------------------------
```

Check diff:

```
svn diff
```

Revert changes:

```
svn revert [file]
svn revert -R [folder]
```

**Note**: Till now, we have seen how to revert changes, which has been made to the working copy. But what if you want to revert a committed revision! Version Control System tool doesn't allow to delete history from the repository. We can only append history. It will happen even if you delete files from the repository. To undo an old revision, we have to reverse whatever changes were made in the old revision and then commit a new revision. This is called a **reverse merge**.

Resolve merge conflict:

```
svn up
Conflict discovered in 'README'.
Select: (p) postpone, (df) diff-full, (e) edit,
        (mc) mine-conflict, (tc) theirs-conflict,
        (s) show all options:
# Then you can resolve the conflict manually, then run this command before committing:
svn resolve --accept=working [conflicted file(s)]
```

Create tags:

```
svn copy --revision=4 trunk/ tags/basic_array_operations # this will create a tag inside tags folder which needs to be committed
ls -l tags/ # check all created tags
svn copy ^/trunk ^/tags/release-1.0 -m "Tag release 1.0" # cleaner way to create tags
```

Create a branch:

```
svn copy ^/trunk ^/branches/feature-schema-redesign -m "Create schema redesign branch"
```

Merge a branch:

```
svn merge ../branches/jerry_branch/
```

Display all the files in the SVN repository without creating a new working copy:

```
svn list
```

To switch to a branch:

```
svn switch ^/branches/feature-schema-redesign
```

To lock a file:

```
svn lock filename_path
svn lock --force filename # if it was already locked by another user
```

**Note**: You run a lock command that puts a flag on the file with which you are working. This lock informs that the file is blocked and only you can alter and commit it. Other users won't be able to modify, delete, or commit the file until you unlock it. Still, other users may be unaware of the locked file. Therefore, they should conduct a regular check of the file status.

To unlock a file:

```
svn unlock filename_path
svn unlock --force filename # If you want to commit the locked file
```
