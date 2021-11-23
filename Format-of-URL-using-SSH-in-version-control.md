Since version 2.44, iVim supports to connect to remotes via SSH in version control.

iVim is a little bit "picky" on the format of the SSH URL:

1) Usually, a SSH URL that you would probably use on the command line *git* has the following format:
`git@host.com:username/repo.git`

2) In iVim, the SSH URL needs to be changed into `ssh://git@host.com/username/repo.git`. Otherwise, iVim would complain.