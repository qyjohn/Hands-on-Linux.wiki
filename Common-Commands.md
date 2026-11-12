## OS


### Find the biggest file

~~~~
sudo find / -xdev -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -20 | numfmt --field=1 --to=iec --suffix=B
~~~~

- find / — searches from the root directory.
- -xdev — stays on the root filesystem (does not cross into other mounted filesystems).
- -type f — includes only regular files.
- sort -nr — sorts by size, largest first.
- head -20 — displays the 20 largest files.
- numfmt — converts sizes into readable units (MB, GB, etc.).


## Networking