# Scoop bucket for DBGL Extended Edition

[DBGL Extended Edition](https://github.com/mrmercy82/dbgl-extended-edition) is an unofficial continuation of
DBGL (DOSBox Game Launcher) by Ronald Blankendaal: a front end for DOSBox, DOSBox Staging, DOSBox-X and ScummVM.

## Install

```
scoop bucket add dbgl https://github.com/mrmercy82/scoop-dbgl
scoop install dbgl/dbgl-ee
```

DBGL then is in the Start menu under "Scoop Apps" > "DBGL Extended Edition". It comes with its own Java 21.

Profiles, settings and games are kept in `%LOCALAPPDATA%\DBGL`, not in the folder of Scoop, so they stay
through updates and when DBGL is uninstalled.

## Update

```
scoop update dbgl-ee
```

DBGL installed with Scoop does not update itself with one click (from 0.101 alpha 57 on it names this command).

## Note

These are alpha versions. Please back up `%LOCALAPPDATA%\DBGL` from time to time.
Questions and bug reports: [issues of DBGL Extended Edition](https://github.com/mrmercy82/dbgl-extended-edition/issues).
