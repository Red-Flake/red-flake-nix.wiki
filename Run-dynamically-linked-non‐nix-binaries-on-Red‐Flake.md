You can use `nix-alien` to run dynamically linked binaries on Red-Flake.
<br>
<br>
The problem:
```bash
$ ./httpx
Could not start dynamically linked executable: ./httpx
NixOS cannot run dynamically linked executables intended for generic
linux environments out of the box. For more information, see:
https://nix.dev/permalink/stub-ld
```


or


```bash
$ ./httpx
bash: ./httpx: No such file or directory
```

or

```bash
$ ./tor-browser/Browser/updater
./tor-browser/Browser/updater: error while loading shared libraries: libgtk-3.so.0: cannot open shared object file: No such file or directory
```

<br>

Trying to run dynamically linked libraries on NixOS does not work out of the box.

<br>

With `nix-alien` we can run the binary inside a FHS shell with all needed shared dependencies to execute the binary

Usage:
```bash
nix-alien <binary>
```
<br>

Example:
```bash
❯ nix-alien ./httpx

    __    __  __       _  __
   / /_  / /_/ /_____ | |/ /
  / __ \/ __/ __/ __ \|   /
 / / / / /_/ /_/ /_/ /   |
/_/ /_/\__/\__/ .___/_/|_|
             /_/

                projectdiscovery.io

[INF] Current httpx version v1.3.3 (outdated)
```

<br>

To pass arguments to the application:
```bash
nix-alien ./httpx -- --foo bar
```

<br>

Instead of `nix-alien` we can also use `nix-alien-ld`:
```bash
❯ nix-alien-ld ./httpx

    __    __  __       _  __
   / /_  / /_/ /_____ | |/ /
  / __ \/ __/ __/ __ \|   /
 / / / / /_/ /_/ /_/ /   |
/_/ /_/\__/\__/ .___/_/|_|
             /_/

                projectdiscovery.io

[INF] Current httpx version v1.3.3 (outdated)
```
This will spawn a wrapped binary with `NIX_LD_LIBRARY_PATH` and `NIX_LD` setup. The resulting `default.nix` file will be saved to `$XDG_CACHE_HOME/nix-alien/<path-uuid>/nix-ld/default.nix`, making the next evaluation faster. The cache is based on the binary absolute path. You can also pass `--recreate` flag to force the recreation of `default.nix` file, and `--destination` to change where `default.nix` file will be saved.
