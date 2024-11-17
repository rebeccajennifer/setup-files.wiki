# Notes

This page describes general development notes. My intention is to move these notes to other wikis over time.

## Git

### Submodules

#### Add Submodule

To add a submodule, first add the repository in the web interface of your Git remote host, e.g. GitHub or Azure DevOps.

In the repository that you would like to use to contain the submodule, use the following command:

```bash
git submodule add <submodule address>
```

E.g.
```bash
git submodule add git@github.com:rebeccajr/test-submodule.git
```

#### Initialization

When first adding a submodule, or when cloning a repository with submodules you must run:

```bash
git submodule update --init --recursive
```

**Note** The `--recursive` flag is only necessary if there are nested submodules, however it won't hurt anything if there aren't nested submodules.

#### Update Submodule

After the initialization of a submodule, to simply update that submodule, i.e. pull down any new commits, run:

```bash
git submodule update --recursive
```