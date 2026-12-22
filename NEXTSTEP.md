# Porting to NeXTSTEP 3.3

This tree began as a copy of openstep-pkg (OPENSTEP 4.2), with its whole history.

## What is expected to differ

These points are from general knowledge of the two systems, not from tests.  Check each
with `sh ./nextstep-probe` on a 3.3 machine before relying on it.

| | OPENSTEP 4.2 | NeXTSTEP 3.3 | What it affects |
|---|---|---|---|
| Compiler | gcc 2.7.2 | an older gcc (2.5.8) | the stock-cc bootstrap packages; `-traditional-cpp`, `-m486`, `-mv8` |
| Linking | dyld and frameworks | fixed-address shared libraries (`libsys_s`), no dyld | `-framework`, `-bind_at_load`; gcc42's specs and startup files |
| C library | in System.framework | `libsys_s`, POSIX calls in a separate `-lposix` | configure results, `-D_POSIX_SOURCE` |
| Headers | also in `/NextLibrary/Frameworks` | `/NextDeveloper/Headers` only | builds that read the framework headers |
| Objective-C | Foundation and the OpenStep AppKit | the older AppKit (`NXApp`, `List`), Foundation not in the base system | every native application |
| Architectures | i386, m68k, sparc | the same, and hppa | gcc42 has no hppa port |

## Order of work

1. Run `nextstep-probe` and correct the table above.
2. The packages built with the stock cc: pdksh, patch, grep, gawk, texinfo, gzip, tar,
   then openssl, ca-certificates and wget-bootstrap, then make, m4, bison, flex, coreutils.
3. cctools (x86) and gcc42.  This is the big one: the target is `openstep4` throughout, and
   a `nextstep3` one has to link without dyld.  About two thirds of the packages need it.
   `PKG_TARGET` in `pkg` stays `*-next-openstep4` until then.
4. The packages that need only gcc42, starting with zlib and ncurses.
5. Decide about the Objective-C packages.  Those written for the OpenStep AppKit
   cannot build on 3.3 as they are: class-dump, openmail, pantomime, vlc, the AppKit
   interface of jadehack, and stepssh, steptty, ratchat, kallisti, stephack and pilcrow.
   mpg123, sdl12, emacs, quake2 and netsurf-openstep also need a look.

## Taking changes from openstep-pkg

    git remote add openstep https://github.com/jadenekotenshi/openstep-pkg
    git fetch openstep
    git merge openstep/main

`STATUS.md` was renamed to `STATUS-openstep42.md` here, so changes to it should follow the rename.
