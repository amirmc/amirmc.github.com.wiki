I've been learning OCaml for some time now but not really had a problem that
I wanted to solve. As such, my progress has been rather slow and sporadic
and I only make time for exercises when I'm travelling. In order to focus my
learning, I have to identify and tackle a problem. That's usually the best
way to make headway and I recently found something I can work on.

As I've been trying to write more blog posts, I want to be able to keep as
much content on my own site as possible and syndicate my posts out to other
sites I run. Put simply, I want to be able to take multiple feeds and merge
them into one feed, which will be served from another site. In addition, I
also want to render that feed as HTML on a webpage. All of this has to
remain within the OCaml toolchain so it can be used as part of
[Mirage][mir-www] (i.e. I can use it when
[building unikernels][jekyll-unikernel]). 

What I'm describing might sound familiar and there's a well-known tool that
does this called [Planet][]. It's a 'river of news' feed reader, which
aggregates feeds and can display posts on webpages. However, it's been some
time since the [original Planet][], written in Python, has had any work on
it (7 years) and also it's successor [Venus][] seems to have gone quiet
(3 years). There appears to be an active Ruby version called [Pluto][],
which has been around for 2 years (with fairly recent commits). 

\[Rant: Frankly, the naming of these versions leaves a lot to be desired.
When you know exactly what you're supposed to Google for you're fine, but
until then you're just on a random-walk through space websites. I'm lucky I
managed to get to the Wikipedia page.\]

## Benefits of a Planet in pure OCaml

Although I could use the one of the above options, it would be much more
useful to keep everything within the OCaml ecosystem.  This way I can make
the best use of the [unikernel approach][unikernel] with Mirage (i.e lean,
single-purpose appliances). Obviously, the existing options don't lend
themselves to this approach and there are [bugs][] as a lot has changed on
the web since Planet Venus (e.g the adoption of HTML5). Also, it will be a
lot easier for me to get my head around a new project if there are other
implementations I can get some inspiration from, rather than embarking into
completely uncharted territory.

In addition, the OCaml version doesn't need to (and *shouldn't*) be written
as one monolithic library.  Instead, having a set of smaller, reusable
components that present clear interfaces to each other would make things
much more maintainable and substantially more useful to others. [OPAM][]
makes managing dependencies easy so having a number of single-purpose
libraries is A Good Thing and costs almost nothing.  This approach has
already worked well with examples like an [IP address library][ipaddr] and
the [OCaml markdown library][OMD], which can be used by multiple projects.
In this case, I'm interested in starting with a method for dealing with Atom
feeds and working my way up from there. Perhaps I'm being overconfident but
if I can break things up appropriately then it feels like this should be an
achievable project. 


## Identifying the components

This step is largely straightforward as we have a piece that deals with the
consumption and manipulation of feeds and another that takes the result and
emits HTML. This is also how the original Planet is put together, with a
library called [feedparser][] and another for templating pages.  I haven't
really looked beyond this but I'm sure that these can be broken down even
further.

### What already exists?

Since I'm claiming the individual pieces might be useful then it's worth
looking to see what currently exists. The easiest way to do this is via the
[OPAM package list][opam-list]. Some quick searches for `RSS`, `XML` and
`web` brings up a lot of packages. The most relevant of these seem to be
[xmlm][], [ocamlrss][] and [cow][]. I noticed that nothing appears, when
searching for `Atom`, but I am aware that `cow` has an Atom module for
creating feeds so there may be other code I'm missing. In terms of turning
feeds into pages, I'm aware of [rss2html][] used on the [OCaml][] website
and there are likely to be others. I get the feeling that once you have a
well formatted feed, it's reasonably easy to get to HTML.

Overall, a number of components already exist but it's not obvious if
they're compatible and there are still gaps (e.g atom). Since I also want to
minimise dependencies, I'll try and use whatever works but may ultimately
have to roll my own.

## Initial requirements

As this is an exercise for me to learn OCaml, I need to break it down into
bitesize pieces and take each one at a time. Practically speaking, this
means limiting the scope to be as narrow as possible while still producing a
useful result *for me*.  That last part is important as I have specific
needs and it's likely that the first thing I make won't be particularly
interesting for many others. For example, I only want to deal with Atom
feeds as that's what I generate on this site and on the other sites I run.
For the moment, and as a first step, I only want to produce a combined atom
feed.

To make my requirements more concrete:

- Only consider Atom feeds for now (ignore RSS)
- Be able to consume at least 2 Atom feeds and emit one combined feed
  - Take two tag-based feeds from my personal site as a starting point
  - Be able to de-dupe content based on the unique IDs
- No database or storage (construct it afresh every time)
- Minimise library dependencies

Perhaps these requirements are already too much and I may decide to dial it
down even further (e.g just figure out how to consume *one* feed), but I
won't really know until I get started. For example, I can imagine that I'll
need one bunch of code to deal with Atom feeds and then perhaps I can make
another (feedparser), that depends on it and others to deal with general
feeds.


### Timeframes and workflow

I've no idea how long this might take. I'm treating this as a side-project
for the moment and although there are many people out there who could knock
out a working version of everything in a week or two, I'm not one of them
(yet). There are a lot of ancillary things I expect to learn on the way,
like packaging and improving my knowledge of Git and build systems. It may
even be the case that others start work on parts of this ans ship things
sooner but that's great as I'll probably be able to use whatever they create
and move further along the chain.

Everything will be done in the open, warts and all, so I expect to make
embarrassing mistakes as I go. You can follow along on my freshly created
[OCaml Atom][] repo, and I'll be using the issue tracker as the main way of
dealing with features and bugs. Let the fun begin.

<!-- links -->

[mir-www]: http://openmirage.org/
[jekyll-unikernel]: http://amirchaudhry.com/from-jekyll-to-unikernel-in-fifty-lines

[Planet]: http://en.wikipedia.org/wiki/Planet_(software)
[original Planet]: http://www.planetplanet.org
[Venus]: https://github.com/rubys/venus
[Pluto]: https://github.com/feedreader/pluto

[unikernel]: https://queue.acm.org/detail.cfm?id=2566628
[bugs]: https://forge.ocamlcore.org/tracker/index.php?func=detail&aid=1349&group_id=1&atid=101

[OPAM]: https://opam.ocaml.org/
[OMD]: https://opam.ocaml.org/packages/omd/omd.0.9.7/
[ipaddr]: https://opam.ocaml.org/packages/ipaddr/ipaddr.2.4.0/

[feedparser]: https://pypi.python.org/pypi/feedparser/

[opam-list]: http://opam.ocaml.org/packages
[xmlm]: https://opam.ocaml.org/packages/xmlm/xmlm.1.2.0/
[ocamlrss]: https://opam.ocaml.org/packages/ocamlrss/ocamlrss.2.2.2/
[cow]: https://opam.ocaml.org/packages/cow/cow.0.9.1/
[rss2html]: https://github.com/ocaml/ocaml.org/blob/master/script/rss2html.ml
[OCaml]: http://ocaml.org

[OCaml Atom]: https://github.com/amirmc/ocamlatom
