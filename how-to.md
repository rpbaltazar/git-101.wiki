# How to use Git?

Assuming that you have a Git server available, either self hosted or using one of the existing providers,
the basic concepts that you have to understand are:

- [Create a repository](#create-a-repository)
- [Clone a repository](#clone-a-repository)
- [Pull the changes from remote to local](#pull-changes)
- [Add files/folders to the repository](#add-files)
- [Commit the changes locally](#commit-changes)
- [Push the changes to remote](#push-changes)
- [Create a branch](#new-branch)
- [Merge a branch](#merge-branch)
- [Conflict resolution](#conflict-resolution)
- [Create a tag](#create-a-tag)

## Create a repository

The whole process starts by creating a git repository. This can either be done locally or remotely.

### Remotely

Login into your git server and find the option create a repository. In github, it looks like [image here].
This will create your repository remotely. Once this step is done, you can [clone the repository](#clone-a-repository)
to your machine and start working locally. Making your changes.

### Locally

If at the moment you don't have internet connection, but you want to start tracking the changes in your files, you can
star the Git repository locally. For doing that, you'll need to run the following command in your terminal:

```bash
~/code/your-project-folder$ git init
```

Please note that this simply initializes the folder as being a git repository. You stil need to create the repository remotely and
configure the origin in your machine in order to connect the local repository with the remote.

Once you've created your repository remotely, and as mentioned before, you'll need to add the remote origin to your local.
You do so by executing the following in your terminal:

```
~/code/your-project-folder$ git remote add origin <repository url>
```

Please note that this process of creating a remote repository, initializing the git repository locally and then adding the remote can also be used
for situations where you already have a folder with code that you want to start tracking.

## Clone a repository

Cloning a repository is the action of getting an existing remote into your local. As the name suggests, you'll be cloning the existing remote repository
into  your machine. You can do that by running the following in your terminal:

```bash
~/code$ git clone <repository url>
```

This will create a local copy of the most recent version of the remote repository.

## Pull changes

After cloning the repository you are able to make local changes to it. They won't be synchronized with the remote until you decide to do so.
This doesn't stop other people working in the same code base to continue their work and commit changes to the remote. (Remember the [distributed development](what-is-git#what-makes-it-special)).

This means that there has to be a way to synchronize your local repository with the remote. This is done through the pull command.

```bash
~/code/your-project-folder$ git pull
```

If you execute git pull directly, it will try to [merge](what-is-git#what-makes-it-special) the latest version of the repository with your current local version.
Assuming that the merge algorithms worked fine and no conflicts were found, this will create a commit message saying that there was a merge of the code on version
xxxxxx with the code on version yyyyyy.
Sometimes this can be annoying and does not bring a big advantage. Instead, you can use

```bash
~/code/your-project-folder$ git pull --rebase
```

*Warning:* Using this command will make the history of the repository look clean but it is actually re-writting the history. So please use with caution.
Remember Uncle Ben:
> With great power comes great responsability

## Add files

Git wouldn't be much of a use if you couldn't add your new code to your repository. For that there is the add command.

```bash
~/code/your-project-folder$ git add <pattern>
```

Notice that I mention pattern after git add. This means that git add follows a regex. Every file that is not in the git tree and matches the regex
will be added to your git tree.
Also please note that adding a file to the git tree does not make it automatically ready for others to [pull](#pull-changes). This records your intention
of tracking the changes in this file or folder. Once you've added the desired files/folders to the git tree, you will need to [commit](#commit-changes) them and only then send
them to the remote repository.

## Commit changes

```bash
~/code/your-project-folder$ git commit -m "Meaningfull message"
```

## Push changes

Once your changes are all ready to send to the server, you can execute the following:

```bash
~/code/your-project-folder$ git push
```

This will send your version to the repository server.

## New branch

```bash
~/code/your-project-folder$ git co -b <your-new-branch-name>
```

## Merge branch

```bash
~/code/your-project-folder$ git merge <your-new-branch-name>
```

## Conflict resolution

Sometimes, when multiple developers edit the same code base, there are some conflicts regarding file changes.
If this happens, git will prompt you to solve the conflict issue.

A conflict is identified in the file, and a diff between the two versions is shown. This is represented as:

```
  <<<<<<< HEAD
    <link type="text/css" rel="stylesheet" media="all" href="style.css" />
  =======
    <!-- no style -->
  >>>>>>> master
```

So you can see, that your current version has a link tag while the master branch has a comment saying no style.

To solve this conflict, you'd choose which version you want to keep (either HEAD or master) and delete the rest.
Here is how it should look after you resolve the conflict, assuming you want to keep the style tag.

```
    <link type="text/css" rel="stylesheet" media="all" href="style.css" />
```

After resolving the conflict, you should [add the file](#add-files) and [commit](#commit-changes) the conflict resolution.

## Create a tag

Sometimes, in your project, you need to mark a point in time because something special happened regarding that code base.
For example, you have your code ready for production and you close a development cycle. When this happens it is common to
create a tag. It is also common, if you are developing iteratively that this tag refers to a version or a date. This way you
can easily refer to it just by saying 'v0.1' or 'release-2015-09-05'.

To create a tag, you have two options, one with a annotation and one without.

To create a tag with annotation you use the following:

```bash
~/code/your-project-folder$ git tag -a <your-tag-name> -m "Meaningful message"
```

To create a tag without any annotation:

```bash
~/code/your-project-folder$ git tag <your-tag-name>
```
