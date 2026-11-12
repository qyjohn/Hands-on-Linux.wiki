## OS


### Find the biggest file

~~~~
find /path/to/directory -type f -printf '%s %p\n' | sort -nr | head -20
~~~~

- `find /path/to/directory` — searches from the specified directory.
- `-type f` — includes only regular files.
- `-printf '%s %p\n'` - prints out file size and file path.
- `sort -nr` — sorts by size, largest first.
- `head -20` — displays the 20 largest files.


## Networking