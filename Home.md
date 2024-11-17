This Wiki describes my steps for setting up a new development environment. Note that your required apps might be different for your use.

## Submodules
This repository has a submodule, `color-scheme-creator` which contains a program to generate a color scheme for different shell environments. See the wiki for that repository for more information on the Color Scheme Creator.

When first cloning this repository, initialize and update the submodule(s):

```
git submodule update --init --recursive
```

After the first `init`, to update the submodules, do the following command:

```
git submodule update --recursive --remote
```

**Note** Ad the time of writing, this repository doesn't have nested submodules so the `--recursive`` flag is not necessary. However, it won't hurt anything and is a good habit just in case a submodule *does* have a nested submodule.
