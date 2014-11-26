This is an area to gather suggestions for projects involving Mirage, suitable for different skill levels.  Drop a line to <mirageos-devel@lists.xenproject.org> if you're interested in starting on one of these.

## New Libraries

### Bigarray parser generator

[FastParsers](https://github.com/begeric/FastParsers) is a Scala parser library which uses macros to transform easy-to-write parser combinators into efficient recursive-descent backtracking parsers. The generated parsers are about 20x faster than Scala's parser combinator library even though its interface stay about the same.

An OCaml equivalent that uses Cstruct under the hood to do zero-copy parsing would permit a big speed boost in Mirage's protocol stacks.

Difficulty: ★★★★☆

### Smart-HTTP Git protocol

[ocaml-git](https://github.com/mirage/ocaml-git) is an implementation of OCaml in pure OCaml. It currently supports only a subset of the Git protocols. It would be nice to extend it to support the [smart HTTP](http://git-scm.com/blog/2010/03/04/smart-http.html) protocol, which is actually quite easy to add with the current codebase.

Mentor: [Thomas Gazagnaire](https://github.com/samoht)

Difficulty: ★★☆☆☆

### Local synchronisation between Git repositories

[ocaml-git](https://github.com/mirage/ocaml-git) is an implementation of OCaml in pure OCaml. It currently supports only a subset of the Git protocols. It would be nice to extend it to support synchronisation between local repositories.

Mentor: [Thomas Gazagnaire](https://github.com/samoht)

Difficulty: ★☆☆☆☆