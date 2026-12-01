# VBCC / VASM / VLINK

A proxy-repository for a cross-compilation environment for the Commodore Amiga, using [VBCC](http://www.compilers.de/vbcc.html)

(See [test.sh](test.sh))

This is a fork of [erique/vbcc_vasm_vlink](https://github.com/erique/vbcc_vasm_vlink).
It adds a GitHub Action that builds vasm and vlink for a workflow, so that
a project that needs the two tools in its CI does not depend on a download
from the authors' sites.

## What is here

The source archives as their authors publish them, unmodified:

| File | What | Version |
|---|---|---|
| `vasm.tar.gz` | the vasm assembler | 2.0d (23-Nov-2025) |
| `vlink.tar.gz` | the vlink linker | 0.18a (08-Nov-2025) |
| `vbcc.tar.gz`, `vbcc_unix_config.tar.gz`, `vbcc_target_*.lha` | the vbcc compiler and its Amiga targets | see `vbcc.pdf` |
| `vasm.pdf`, `vlink.pdf`, `vbcc.pdf` | their manuals | |

There are no binaries in this repository, in its releases or in the
artifacts of its workflows, and there should never be.

## The Action: vasm and vlink in a workflow

```yaml
    steps:
      - uses: actions/checkout@v6
      - uses: gillham/vbcc_vasm_vlink@<commit>
      - run: vasmm68k_mot -Felf -o prog.o prog.asm && vlink -o prog prog.o
```

Give the full hash of a commit of this repository in place of `<commit>`,
not a branch: then what your workflow builds cannot change under it.

The Action unpacks `vasm.tar.gz` and `vlink.tar.gz`, builds them with
`make` on the runner of **your** workflow and puts the two tools on the
`PATH`.  The built tools are kept in the cache of your repository, under a
key made from the archives, so they are built once for each version.

| Input | Default | |
|---|---|---|
| `cpu` | `m68k` | vasm's CPU module |
| `syntax` | `mot` | vasm's syntax module; the tool is named `vasm<cpu>_<syntax>` |

The output `bin` is the directory that holds the tools.

It is meant for GitHub's Linux, macOS and Windows runners (it needs `bash`
and `make`); the workflow [action.yml](.github/workflows/action.yml) tries
it on the three.

Do not put the built tools into an artifact, a release or a repository:
see the next section.

## The licences: read this before you use it

vasm and vlink are not open source software.  Their manuals say (vasm 2.0d,
`doc/vasm.texi`):

> vasm is copyright in 2002-2025 by Volker Barthelmann.
>
> This archive may be redistributed without modifications and used
> for non-commercial purposes.
>
> An exception for commercial usage is granted, provided that the target
> CPU is M68k and the target OS is AmigaOS. Resulting binaries may be
> distributed commercially without further licensing.
>
> In all other cases you need my written consent.
>
> Certain modules may fall under additional copyrights.

and (vlink 0.18a, `vlink.texi`):

> vlink is copyright 1995-2025 by Frank Wille.
>
> This archive may be redistributed without modifications and used
> for non-commercial purposes.
>
> An exception for commercial usage is granted, provided that the
> target OS is AmigaOS/68k. Resulting binaries may be distributed
> commercially without further licensing.
>
> In all other cases you need my written consent.

What follows is how this repository is arranged to stay within those terms.
It is the maintainer's reading and not legal advice; the authors' word is
what counts, and their addresses are in the manuals.

- The archives here are the authors', byte for byte.  That is the
  redistribution "without modifications" that the terms allow.
- The Action distributes no binary.  It is a recipe: the tools are compiled
  on the runner of the workflow that uses it, as if you had downloaded the
  archive and typed `make`.
- **The terms bind you, the user, too.**  Using the tools for a program
  that you sell is commercial use.  Unless that program is for AmigaOS on
  the 68000 family, you need the authors' written consent, whether you got
  the tools through this Action or anywhere else.
- Newer versions may have other terms: the vlink page now also says that no
  part of its distribution may be used to train machine learning systems.
  Read the terms of the version you use.

vbcc has terms of its own: see `vbcc.pdf`.

## Updating an archive

Replace `vasm.tar.gz` or `vlink.tar.gz` with the authors' new one, unchanged,
and say in the commit which version and date it is.  The workflows build it
on the three systems; the Action's cache key changes with the archive, so
every user builds the new version on their next run.
