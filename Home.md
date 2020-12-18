> [Cirrus-CI branch](https://cirrus-ci.com/github/hilbix/snapraid)

What's this about?

I am very curious, what goes onto my machine.  I trust debs signed by Debian/Ubuntu, but no other.  So as long as there is no official Debian maintained SnapRAID out there, I have to do some checks myself.  Sigh.

- I do not do a functional audit, so I do not check the proper functioning.
- All I do is to look for obvious things under Linux.
- **All changes to Windows only code are ignored by me!**
- Only the `master` branch is examined.

My progress is tracked with two branches:

- `sec-audit-high` is the newest commit examined (usually tracks `master`)
- `sec-audit-low` is the oldest commit examined (so there is still a lot to do)


# Compile

This is the script which I use to compile SnapRAID:

```
#!/bin/bash

cd "$(dirname "$0")/snapraid" || exit

OOPS() { { printf 'OOPS:'; printf ' %q' "$@"; printf '\n\n'; } >&2; exit 23; }
e() { local r="$?"; echo "$@" || OOPS echo "$@"; return $r; }
x() { e =====================================; e exec "$@"; e -------------------------------------; "$@"; e -------------------------------------; e ret$? "$@"; e; }
o() { x "$@" || OOPS exec status $?: "$@"; }

git_status_clean()
{
local v
v="$(git status --porcelain)" || return
[ -z "$v" ]
}

o git_status_clean
o autoreconf -i
o ./configure
o make clean all
o git_status_clean
o sudo make install
```