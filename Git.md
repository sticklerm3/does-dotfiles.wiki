# Git Stuff

## Git on the Server

### The SSH Protocol:

```shell
$ git clone ssh://[user@]server/project.git
```

or you can use scp like syntax:

```shell
$ git clone [user@]server:project.git
```

When using an SSH server with an account `git` and other users can SSH into it, start an empty repo with git init --bare

```shell
$ cd git/repos
$ mkdir project.git
$ git init --bare
Initialized empty Git repository in /Users/Git/repos/project.git
```

The `--shared` argument can also be passed to let multiple users have write and push access to the repo.
