# Mirage OS Archives

## Mirage OS releases

[Mirage OS][mirage] is a library operating system that constructs [unikernels][] for secure, high-performance network applications across a variety of cloud computing and mobile platforms. As such, Mirage OS is a *collection* of libraries and tools, as well as a development workflow. This means that any given release is a set of related libraries, intended for use by application developers, with various dependencies and independent version numbers.

All Mirage OS libraries are released via the [OCaml Package Manager][opam] (OPAM), which makes it easy for developers to obtain the libraries, with OPAM managing the dependencies. To being using Mirage OS, you must first [install OPAM][opam-install]. Once OPAM is installed, obtaining the latest release of Mirage OS is as simple as `opam install mirage`.

Although we do not recommend using outdated package sets, below are links on how to obtain previous versions.  These outdated versions of the Mirage packages set are *unsupported* and we encourage all users to remain up to date.  Keeping your package set up to date is as as easy as `opam update`, followed by `opam upgrade`. We recommend you do this on a regular basis to benefit from frequent bug fixes and new features.   

## Mirage OS 2.x

**Current release**

To being using Mirage OS, you must first [install OPAM][opam-install]. Once OPAM is installed, obtaining the latest release of Mirage OS is as simple as `opam install mirage`.  See the [v2.0 announcement][mirage-20] for changes and information on the major new libraries.

## Mirage OS 1.x

**Unsuported** - *This release of the Mirage package set is unsupported and developers should use the latest version.* 

To being using Mirage OS, you must first [install OPAM][opam-install]. If you really would like to install the older, unsupported, package set then you simply need to `opam install mirage.1.1.3`, which will give you the most up-to-date packages set for the 1.x branch. See the [v1.0 announcement][mirage-10], and [v1.1 announcements][mirage-11] for changes and to get started with the libraries.

If you have already installed an older version and would like to upgrade to the current release then simply do the following:

```
$ opam remove mirage
$ opam update && opam upgrade
$ opam install mirage
```

[mirage]: http://openmirage.org
[unikernels]: http://queue.acm.org/detail.cfm?id=2566628
[Xen]: http://xen.org/
[opam]: http://opam.ocaml.org
[opam-install]: http://opam.ocaml.org/doc/Quick_Install.html
[mirage-20]: http://openmirage.org/blog/announcing-mirage-20-release
[mirage-10]: http://openmirage.org/blog/announcing-mirage10
[mirage-11]: http://openmirage.org/blog/mirage-1.1-released

