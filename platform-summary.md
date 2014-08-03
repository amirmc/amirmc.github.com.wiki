***Links within the page are brittle - please be wary about what you edit.***

****

**Timeline for posts**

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

## Summary posts

### Overview

**Critical** - *Amir*  
Need at least one post as an overview, that covers the whole ethos
and the workflow we are aiming for. This would later become the 
entry point for people to catch up with platform work and future
posts can back-reference this one.  Amir can put together a draft.

### OPAM 1.2

**Critical** - *Loius*  
Need an overview post on OPAM 1.2 features as these feed into
each of the subsequent posts that are planned.

### Recap

**Critical** - *Anil*  
- Last post of the series


## Develop/Build

### IDEs

**Supporting** - *Fred and ??*  
Improvements to tools that integrate with IDEs.
Mainly Merlin but would be good to have at least one other item mentioned.

### OPAM Pin

**Critical** - *Loius*  
Improved pin workflow
  - template generation
  - pin and dev

### Assemblage

**Critical** - *ThomasG & DanielB*  
  - merlin integration
  - ctypes/cstubs integration
  - not a build system: it generates Makefiles, jengaroots (future), etc,
  - findlib integration

This can give the example of producing Makefiles but also forward
reference a future post that talks about Jenga roots.

### Ctypes

**Supporting/Critical?** - *Jeremy*  
  - assemblage integration
  - how stub generation works (wrt build particularly)

### Jenga

**Supporting** - *Nick or Mark?*  
  - conceptual overview
  - small examples

This can back-reference the Assemblage post, which explains how the
Jengaroot was created, and continue from there.

## Publish

### OPAM PRs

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

## Document

### opam2web

**Critical** - *David Sheets*  
- what it does now (how web pages are generated)
- flexible layers
  - inclusion of documentation, iocaml, test results, platform support matrix, etc.
- style integration with ocaml.org (and maybe deeper integration)

### OPAM-doc

**Critical** - *Leo*  
- differences from ocamldoc
- how to use it
- iocaml integeration
- inclusion of resources (images, videos, etc.)
- integration with [Assemblage][]

### IOCaml

**Supporting** - *Andy and Leo*  
- introduction to iocaml
- introduction to iocaml/js
- how to run/deploy them
- integration with [OPAM-doc][]
- integration with opam switches for ocaml/ocaml prs (future)


## Test

### OCamlot

**Critical** - *David Sheets and Anil*  
- OCamlot front-end (computing opam requests from PR)
- how it works now
- what's missing from the current approach
- computing reverse dependencies and rebuilding/retesting
- testing with different sets of optional dependencies

### Test/Travis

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

### Docker

**Supporting** - *Anil*  
- background testing with Docker/Xen
- how it works
- why we do it (strictly: why Anil does it)
- why we need your help

## Distribute

### 0Install

**Supporting** - *ThomasL*  
- `publish-end` - - 0install
- what it is
- opam integration
- mirage integration

****

## Where do we put the blog posts ?
- on github.io/platform... ?
- on mirage ?
- ...

AC: Posts belong on the OCaml Labs website (could be federated in if people wish).

*Anil*: Given the collaborative nature of the work, I feel we should start a blog on opam.ocaml.org, as the site is woefully underused now.  Can be mirrored on the OCL site.

*Amir*: Agree on collaborative nature and I've changed my mind about posts on OCL site. However, we shouldn't be putting any blog-style content on opam.ocaml.org. I feel quite strongly that opam.ocaml.org should be just about the packages/compilers/information about OPAM. In time we want to fold this content into ocaml.org anyway. I'd rather do it on http://ocaml.org proper (somehow). Perhaps we can write articles at http://ocaml.org/platform/{something}?

**Anil: Meta question**: where's the OPAM 1.2 beta announcement and release cycle fitting into the below?

AC: Excellent question.

## General philosophy

 * focus on how things fit together, e.g. ctypes with assemblage, assemblage with jenga, opam with 0install
 * avoid too many firm promises (aspirations are fine)
 * these are tools that work together as part of the platform, not *the* tools that people are obliged to use (mostly).
 * bullet lists are suggestions only
 * *Anil*: should ensure we tell people how to get involved at every stage.

## Week 0

Need at least one post as an overview, that covers the whole ethos
and the workflow we are aiming for. This would later become the 
entry point for people to catch up with platform work and future
posts can back-reference this one.  Amir can put together a draft.

Also need an overview post on OPAM 1.2 features as these feed into
each of the subsequent posts that are planned.

## Week 1 (11-15 August)

##### Develop: Merlin (Fred)

##### CRITICAL - Develop: OPAM 1.2 - improved pin workflow (Louis)
  - template generation
  - pin and dev

##### CRITICAL - Build: Assemblage (Thomas G / Daniel)
  - merlin integration
  - ctypes/cstubs integration
  - not a build system: it generates Makefiles, jengaroots (future), etc,
  - findlib integration

##### Build/Develop: [Ctypes](http://openmirage.org/blog/modular-foreign-function-bindings) (Jeremy)
  - assemblage integration
  - how stub generation works (wrt build particularly)

##### CRITICAL - Build: Jenga (Nick?)
  - conceptual overview
  - small examples


## Week 2 (18-22 August)

##### CRITICAL - Publish-begin: OPAM 1.2 - pull requests (Anil/ Thomas G)
  - how to submit to central opam repository
  - cloning the opam repository, starting from another package entry, generating checksums etc.
  - pushing updates to same branch?
  - squashing history
  - looking at the result of travis ci

##### CRITICAL - Publish: OPAM 1.2 - opam-publish (same as last post but automatic tool) (Thomas G / Louis)
  - how to do (almost) everything in the previous post automatically

##### CRITICAL - Document: OPAM2Web (David Sheets)
  - what it does now (how web pages are generated)
  - flexible layers (inclusion of documentation, iocaml, test results, platform support matrix, etc.)
  - style integration with ocaml.org (and maybe deeper integration)

##### CRITICAL - Document: OPAMdoc (Leo)
  - differences from ocamldoc
  - how to use it
  - iocaml integeration
  - inclusion of resources (images, videos, etc.)
  - integration with assemblage

##### Document: IOCaml (Andy / Leo)
  - introduction to iocaml
  - introduction to iocaml/js
  - how to run/deploy them
  - integration with opamdoc
  - integration with opam switches for ocaml/ocaml prs (future)
 
## Week 3 (25-29 August)

##### CRITICAL - Testing: OCamlot front-end (computing opam requests from PR) (David Sheets / Anil)
  - how it works now
  - what's missing from the current approach
  - computing reverse dependencies and rebuilding/retesting
  - testing with different sets of optional dependencies

##### CRITICAL - Testing: OPAM 1.2 - new test depend/flag (Louis)
  - explain the new feature
  - integration with ocamlot

##### CRITICAL - Testing: travis coordination service to run platform tests (Anil)
  - how it works now (testing ubuntu/osx)
  - support for exotic platforms
  - explain how the ssh key stuff works and why it's secure

##### Testing: background testing with [Docker/Xen](http://anil.recoil.org/2013/11/15/docker-and-opam.html) (Anil)
  - how it works
  - why we do it (strictly: why Anil does it)
  - why we need your help

##### Publish-end: 0install (Thomas L)
  - what it is
  - opam integration
  - mirage integration

##### CRITICAL - Recap (Anil)
  - how everything seamlessly fits together

## Maybe not

##### Iron (code review): Yaron?

## maybe more

##### OPAM new features (ask Louis)