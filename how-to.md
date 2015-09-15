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
git remote add origin <repository url>
```

## Clone a repository

## Pull changes
