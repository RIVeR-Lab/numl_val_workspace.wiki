> This page contains guidelines to work simultaneously with NASA original repositories, as well as RiVeR forked versions.

# Working with Forked NASA Repositories

As some of us need to frequently modify NASA API source codes, we now have our fork of all NASA repositories on RiVeR. To preserve consistency, everybody is discouraged from manipulation of existing NASA branches, rather, one should create his/her own branch for development.

**IMPORTANT CONVENTION #1**: To be consistent with branch names, every branch name should start with `numl/`.

**IMPORTANT CONVENTION #2**: If you are developing a feature that needs changes on multiple repositories, use the **same branch name** on all of them.

## Initialization

> ASSUMPTION: You have followed instructions [here](https://gitlab.com/nasa-jsc-robotics/valkyrie/wikis/Get-Valkyrie-Code) and have your own copy of the NASA codes.

```bash
cd ~/val_indigo/src

# Adding the RiVeR remote as 'upstream'
find * -maxdepth 0 -type d | xargs -t -I{} git -C {} remote add upstream git@github.com:RIVeR-Lab/forked_{}.git
# OR IF YOU PREFER HTTPS:
find * -maxdepth 0 -type d | xargs -t -I{} git -C {} remote add upstream https://github.com/RIVeR-Lab/forked_{}.git

# Fetch everything from 'upstream'
find * -maxdepth 0 -type d | xargs -t -I{} git -C {} fetch upstream

# Configure pushing defaults
find * -maxdepth 0 -type d | xargs -t -I{} git -C {} config --local push.default tracking
# --or--
# git config --global push.default tracking
```

## Create a new branch and push it to RiVeR

```bash
git checkout -b <branch>
git push -u upstream <branch>
```

## Pull an already existing branch on RiVeR

```bash
git checkout -b <branch> --track upstream/<branch>
```

Next times, it's enough to run:

```bash
git checkout <branch>
git pull
```

## Merging/Rebasing

Let say your branch has been separated from master, and there are new features on the master that you need on your <branch>. Merging does the job:

```bash
git checkout <branch>
git merge master
```

**NOT RECOMMENDED**: Only if you know what you are doing, you can also try `rebase` for a neater commit history:

```bash
git checkout <branch>
git rebase master
# Pushing changes after rebase should be done with '-f' option.
```

## Committing/Pushing

For committing/pushing, act as usual:

```bash
git commit -am "MEANINGFUL YET SHORT COMMIT MESSAGE"
git push
```


