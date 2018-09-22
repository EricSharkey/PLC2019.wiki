# Basic git work flow for PLC:

## One time stuff:

Initial check-out of the PLC repository onto your local computer:

  `git clone https://github.com/EricSharkey/PLC2019.git`

  `cd PLC2019`

Set up some configuration:

  `git config user.name <your github user name>`

  `git config user.email <your email address>`

  `git config branch.autosetuprebase always`

## Everyday stuff:

Get latest version, make changes, check, commit, and push:

  `git pull`

  `vim <files>`

  `git diff`

  `git add <files>`

  `git commit`

  `git push`


***

More Info: [Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials/what-is-version-control)