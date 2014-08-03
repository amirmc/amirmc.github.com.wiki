**Links within this page are brittle - please be wary about what you edit.**

| *Mon 11th*   | *Tue 12th*   | *Wed 13th* | *Thu 14th*   | *Fri 15th*     |
| :----------: | :----------: | :--------: | :----------: | :------------: |
| [Overview][] | [OPAM 1.2][] | [IDEs][]   | [OPAM Pin][] | [Assemblage][] |


| *Mon 18th* | *Tue 19th* | *Wed 20th* | *Thu 21st* | *Fri 22nd* |
| :----------: | :----------: | :--------: | :----------: | :------------: |
| [Ctypes][] | [Jenga][] | [OPAM PRs][]   | [opam2web][] | [OPAM-doc][] |


| *Mon 25th*   | *Tue 26th*   | *Wed 27th* | *Thu 28th*   | *Fri 29th*     |
| :----------: | :----------: | :--------: | :----------: | :------------: |
| [IOCaml][] | [OCamlot][] | [Test/Travis][] | [0Install][] | [Recap][] |

Additional possibilites:
- [Docker][]
- 


[Overview]: #overview
[OPAM 1.2]: #opam-12
[IDEs]: #ides
[OPAM Pin]: #opam-pin
[Assemblage]: #assemblage
[Ctypes]: #ctypes
[Jenga]: #jenga
[OPAM PRs]: #opam-prs
[opam2web]: #opam2web
[OPAM-doc]: #opam-doc
[IOCaml]: #iocaml
[OCamlot]: #ocamlot
[Test/Travis]: #testtravis
[0Install]: #0install
[Recap]: #recap
[Docker]: #docker

****

### Summary posts

#### Overview

**Critical** - *Amir*
Need at least one post as an overview, that covers the whole ethos
and the workflow we are aiming for. This would later become the 
entry point for people to catch up with platform work and future
posts can back-reference this one.  Amir can put together a draft.

#### OPAM 1.2

**Critical** - *Loius*
Need an overview post on OPAM 1.2 features as these feed into
each of the subsequent posts that are planned.

#### Recap

**Critical** - *Anil*
- Last post of the series


### Develop/Build

#### IDEs

**Supporting** - *Fred and ??*
Improvements to tools that integrate with IDEs.
Mainly Merlin but would be good to have at least one other item mentioned.

#### OPAM Pin

**Critical** - *Loius*
Improved pin workflow
  - template generation
  - pin and dev

#### Assemblage

**Critical** - *ThomasG & DanielB*
  - merlin integration
  - ctypes/cstubs integration
  - not a build system: it generates Makefiles, jengaroots (future), etc,
  - findlib integration

This can give the example of producing Makefiles but also forward
reference a future post that talks about Jenga roots.

#### Ctypes

**Supporting/Critical?** - *Jeremy*
  - assemblage integration
  - how stub generation works (wrt build particularly)

#### Jenga

**Supporting** - *Nick or Mark?*
  - conceptual overview
  - small examples

This can back-reference the Assemblage post, which explains how the
Jengaroot was created, and continue from there.

### Publish

#### OPAM PRs

Post in two parts

**Critical** - *ThomasG and Anil*
- OPAM 1.2 pull requests - `publish-begin`
- how to submit to central opam repository
- cloning the opam repository, starting from another package entry, generating checksums etc.
- pushing updates to same branch?
- squashing history
- looking at the result of travis ci

**Critical** - *ThomasG and Louis*
- OPAM 1.2 - opam-publish
- how to do (almost) everything in the above post automatically

### Document

#### opam2web

**Critical** - *David Sheets*
- what it does now (how web pages are generated)
- flexible layers
  - inclusion of documentation, iocaml, test results, platform support matrix, etc.
- style integration with ocaml.org (and maybe deeper integration)

#### OPAM-doc

**Critical** - *Leo*
- differences from ocamldoc
- how to use it
- iocaml integeration
- inclusion of resources (images, videos, etc.)
- integration with [Assemblage][]

#### IOCaml

**Supporting** - *Andy and Leo*
- introduction to iocaml
- introduction to iocaml/js
- how to run/deploy them
- integration with [OPAM-doc][]
- integration with opam switches for ocaml/ocaml prs (future)


### Testing

#### OCamlot

**Critical** - *David Sheets and Anil*
- OCamlot front-end (computing opam requests from PR)
- how it works now
- what's missing from the current approach
- computing reverse dependencies and rebuilding/retesting
- testing with different sets of optional dependencies

#### Test/Travis

Combination of two posts?

**Critical** - *Louis*
- OPAM 1.2 - new test depend/flag
- explain the new feature
- integration with ocamlot

**Critical** - *Anil*
- Travis coordination service to run platform tests
- how it works now (testing ubuntu/osx)
- support for exotic platforms
- explain how the ssh key stuff works and why it's secure

#### Docker

**Supporting** - *Anil*
- background testing with Docker/Xen
- how it works
- why we do it (strictly: why Anil does it)
- why we need your help

### Distribute

#### 0Install

**Supporting** - *ThomasL*
- `publish-end` - - 0install
- what it is
- opam integration
- mirage integration

****
