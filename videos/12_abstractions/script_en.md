# Moore's Law's Waluigi

The biggest force at play in the history of software has been **laziness**. You'll more often see
engineers finding ways to make their job easier than making better programs, and the results are
fascinating.

Exhibit one: the Electron framework. Have you considered that building a native text editor is too
straightforward, and that it would be better to run it on top of an entire Web browser instead?
That's the idea behind Electron: Github wanted to make a text editor that would be easy to modify
with custom plugins, that way unaffiliated developers would add features to their editor without
getting paid. Github selected JavaScript to make this. It's a programming language at the time
mostly used to make Web pages [1] so it didn't make much sense for a desktop application because it
couldn't run natively on computers. But it's widely known [2]; many people would be able to use it,
so Github settled on the very elegant solution to run it atop a pseudo Web browser that eats up your
RAM and CPU just to save on development cost; sorry, to invest in developer experience. The original
plan was to use this approach only for Atom, that is, Github's text editor, but the experiment
morphed into the Electron framework, which itself spawned a plague of similarly inefficient software
[3]. And that's just the tip of the Eisberg, plenty of software looks good on the outside, but when
you check how it's implemented you realize just how much of a terribly inefficient hack job it is
behind the scene. We didn't end up in that mess by mistake, it's a combination of two factors:

- on the hardware side, computers have become vastly more efficient over time; and
- on the software side, there's pressure to add more features and customization while developers
  need to cut costs.

So often, the first thing that goes out the window in software development is performance, because
better hardware makes up for poor optimization [4], and that's how "software is getting slower more
rapidly than hardware becomes faster" [5]. It's totally realistic to have good, non-bloated
software. In fact, the developers from the original Electron team at Github made a new editor with
minimal abstraction overhead. It works great, it's not yet as popular as the editor backed by
Microsoft, and there are not yet as many features and plugins, but I'm definitely noticing a waxing
interest for leaner, better built software.


## Reason 1: Development Costs Decrease

The first reason for that is the cost of software development is decreasing.

In 2020, Shopify announced it would build all of its new mobile apps with React Native instead of
platform-specific tools for Android and iOS [6]. React Native is based on the same philosophy that
underpins the Electron framework: instead of developing platform-specific codebases to target
multiple systems, you build one codebase and run it on top of platform-specific Web engines. Shopify
was getting tired of maintaining codebases for separate platforms, so around 2020 they switched to
React native. As late as January 2025, they were convinced that React Native was the best solution
to make development more efficient [7]. Yet, in September 2026, they pulled a 180 and decided to go
back to native development. React Native has not become suddenly worse within that time, it's just
that, according to experiments conducted by Shopify, coding agents can now translate code across
platforms efficiently. The whole point of React Native is to get one shared implementation instead
of many. That saves development time at the cost of abstraction overhead and decreased performance.
But if coding agents write native implementations rapidly, the benefits evaporate, and, in the case
of Shopify, that motivated removal of React Native [8].

Getting rid of abstraction layers to have more optimized software has been a thing for a long time.
For example, Kafka is an event streaming platform that uses the Java virtual machine. Back in the
90s, the JVM was a really futuristic way to make cross-platform software, but essentially everyone
now finds it slow and cumbersome. It lingers around for the same reason as COBOL does; to maintain
legacy projects. So, Redpanda was made as a replacement of Kafka. It's based on C++ instead of Java
to achieve better performance [9]. I could also name drop DuckDB [10], polars [11], Ruff [12],
marimo [13]. All these projects try to preserve the same features as older software while achieving
better performance. More recently, people make coding agents clean up the spyware in smart TVs or
make a Spotify client that doesn't crash a laptop [14]. AI did not make those things possible, a
person with a ton of free time could have pulled all those things off in 2018, but that would have
taken so long most people did not see the point of doing it.

The biggest counterweight to more rapidly implemented software is inertia. In all the new shiny
projects I shared, the original implementations remain more used than their successors because
there's a risk of breaking dependency if consumers switch them. Adoption is slow and gradual, and
it's even worse in collaborative projects; for example, dependency management in Python. That
language started out as a scripting tool with basically no support to install additional packages,
so the community improvised an impressive variety of tools to fill the void. There was not one
correct way for a package to list its own dependencies, and that caused a lot of headaches, for
instance you'd have to download entire packages to check their dependencies instead of just looking
up metadata on a public index. The community eventually reached a consensus to adopt this as a
standard, and that enable more optimizations. I've often seen people point at uv, a Python package
manager, and say it's fast because it's written in Rust, but the Rust rewrite is not what is driving
most of the performance gain. The real inefficiencies were in bad software decisions everyone was
aware of, but which were hard to fix because everyone had to agree on how to fix them [15].


## Reason 2: Energy Costs Increase

The second one is that the cost of running software is increasing.

In 2010, data centers were becoming more common to meet the demands of, you know, every single
aspect of the economy getting digitalized. Some people got curious about the amount of electricity
they would need. If we double the amount of data centers, would they not consume twice as much?
Well, between 2010 and 2018, the number of compute instances in data centers rose by 550% while
their electricity consumption rose by 6% [14]. And that's because virtualization increased
efficiency. In a classical setup, one physical computer runs one application, like serving up a Web
page or processing transactions of some sort. If that application sits idle, you're wasting most of
the computer's resources. The solution was to run fake computers inside of real computers. You can
run multiple containers on a single computer and the containers will run as isolated user spaces, so
without having to rewrite your application, you can execute it on containers. Although this adds a
layer of abstraction and some overhead, it lets operators use computer resources at max capacity,
which increases efficiency.

*Abstractions* are ways of simplifying a program by hiding internal details and presenting important
features to users; for example, you can use a graphics library to create an application without
having to learn how GPU drivers work. But there's often a cost: programs become layers of different
abstractions that were not necessarily engineered to work well together. That can lead to copying
data for no reason [fragmentation] or looking up references in real time [lookup]; once again,
trading development speed for execution speed.

- Type 1: virtualization (e.g. docker / data centers), save resources
- Type 2: developer experience (e.g. transcompiler prevent unsafe code)

And those abstraction layers don't always hurt performance.
Containers make applications cross-platform without slowing them down [x] and transcompilers makes
code safer without much ill effects [y] for instance.

Rust vs others

Docker vs VM

Killing OOP - cache concerns

- [paper] Recalibrating global data center energy-use estimates
- [top] https://www.science.org/doi/10.1126/science.aam9744 *****


## Reason 3: The Human Side of Things

// 1. communities are better at organizing and communicating (Python)
// 2. more concerns about coordination overhead (e.g. Shopify cut bureaucracy and meetings)

"Rewrite it in Rust" is basically a meme at this point, but rebuilding software is not a panacea.
Some projects, like Redpanda, invested a ton of effort in a full rewrites but got mixed results. In
other cases, "just rewriting" a codebase is really hard. Python started off as a scripting tool with
little support for things like packages installation and distribution, so people incrementally
developed tools to do that but without much cohesive vision. For example, the public index to upload
packages didn't enforce a standardized way to describe metadata, which heavily complicated
dependency resolution. The ecosystem was riddled with other inefficiencies that accumulated over
decades [7]. It was bothersome, but people didn't want to fix them out of fear of breaking existing
features and because they didn't see that much benefit in accelerating a language that is anyways
not used for high performance. After all, pure Python is several times slower than a compiled
language like C [8].

So there was no strong push to address those limitations, but the community gradually woke up from
years of poor improvisation and adopted official standards to configure projects more brainfully.
It's an unglamorous job; it doesn't bring new features to the language, but it did enable new tools
to resolve dependencies much faster. And contrary to established tools, new ones don't need to
keep supporting backward compatibility; they are free to drop slow features and aggressively
implement new optimizations that might break edge cases. They are also free to get written in Rust,
like uv. That's basically a meme at this point, people point at Rust as if it is solving all the
problems, and while it is true that it's faster than pure Python, most issues in this case were
solved by standards and better algorithms that could have been implemented in any language. The hard
part was building consensus among users.


## Reason 4: Moore's Law's Death

Perhaps the most profound reason Wirth's law as we know it is changing is that its hardware
counterpart doesn't really hold anymore.







Well, things are changing fast. The limitations that determined how software has evolved for the
last decades are fundamentally changing

But maybe software bloat can go too far after all. Progress in hardware has been slowing down in
recent years [5], and that means it won't make up for bad software as well as before. And it's not
just a question of using too much computer resources, bloated software can also be harder to
maintain. After Microsoft bought Github, it made room for its own Electron text editor by pulling
the plug on Atom. One of its original developer decided to resurrect it under a new name: Zed. The
original plan was to use Web tech again for it, but not only is that inefficient, they also realized
it complicates access to some features like interactions with the operating system. So they decided
to pull a 180 and make a native program from scratch with Rust. That's a huge shift: instead of
building on top of abstractions, you get a minimal, highly optimized build. The downside is that
it's harder to make plugins and you start with a small user base, but it comes with advantages that
are probably forever out of reach for Electron.


This kind of situation is often presented as a dilemma between convenience and efficiency, but there
are other factors to consider. Of course you don't always have to redo a project from scratch to
improve it; for example, this year, Cloudflare patched specific bottlenecks in the cache entries of
its DNS, that is, the program that resolves Website addresses into IP addresses, and they ended up
with 43 % faster insert time. That didn't need an entire rewrite. And in other cases, going the
other way is actually the best thing to do.



# References

- [1] https://www.wired.com/2015/06/github-atoms-code-editor-nerds-take-universe/
- [2] https://www.electronjs.org/blog/10-years-of-electron
- [3] https://www.howtogeek.com/hate-windows-ram-usage-wait-until-you-find-out-about-electron-apps/
- [4] There is a consensus that Moore's law is slowing down because the size of transistors is
  limited by physical constraints, but there is no consensus on *how fast* Moore's law is slowing down.
  - https://web.archive.org/web/20140706081110/http://news.techworld.com/operating-systems/3477/moores-law-is-dead-says-gordon-moore/ (Moore's opinion)
  - https://www.marketwatch.com/story/moores-laws-dead-nvidia-ceo-jensen-says-in-justifying-gaming-card-price-hike-11663798618 (Jensen Huang's opinion)
  - https://arstechnica.com/gadgets/2022/09/the-intel-arc-a770-gpu-launches-october-12-for-329/ (Intel's opinion)
  - https://www.tomshardware.com/tech-industry/semiconductors/intels-ceo-says-moores-law-is-slowing-to-a-three-year-cadence-but-its-not-dead-yet
  - https://www.eetimes.com/the-impact-of-the-end-of-moores-law-on-the-ai-gold-rush/
- [5] https://www.computer.org/csdl/magazine/co/1995/02/r2064/13rRUwInv7E
- [6] https://shopify.engineering/react-native-future-mobile-shopify
- [7] https://shopify.engineering/five-years-of-react-native-at-shopify
- [8] https://shopify.engineering/back-to-native
- [9] https://www.redpanda.com/blog/redpanda-vs-kafka-performance-benchmark
- [10] https://github.com/duckdb/duckdb
- [11] https://pola.rs/
- [12] https://docs.astral.sh/ruff/
- [13] https://marimo.io/
- [14]
- [15] https://nesbitt.io/2025/12/26/how-uv-got-so-fast.html



- [13] Reverse Engineer Anything
- [14] Recalibrating global data center energy-use estimates



# Jokes

- Water walk by John Cage
- Roller coaster tycoon for weirdoes
- toilette dans Parasite
- Let smart people implement Vulkan and let dumb people use it
- Rust: we are not a cult. Rust people:
  - Taylor Swift concert
- "Everything sucks" applies to every facets of existence except like the old Sailor Moon anime
- Pokemon brilliant pearl reused the same code
- The Odyssey thesis statement VS Web tech
- Gohma laying eggs -> electron spawning other stuff
- "I thought hardware slowing down would motivate more optimization; turns out getting developers away from keyboards was the only solution"

- https://danluu.com/input-lag/
- https://en.wikipedia.org/wiki/Software_bloat#Examples
- https://en.wikipedia.org/wiki/Moore's_law
- https://xkcd.com/1987/


## Scratchpad

Exhibit one: computers have become more powerful by orders of magnitude since the 70s, yet their
response latency, that is, the time between pressing a key and seeing the corresponding character on
screen, has not changed much [1]. The same happens with Microsoft Office: the program becomes slower
with new versions, but computers get faster at the same time; things balance out and the product
remains equally bad over time [2] [3]. In short, "software is getting slower more rapidly than
hardware becomes faster" [4].

- [1] https://danluu.com/input-lag/
- [2] https://www.infoworld.com/article/2331126/fat-fatter-fattest-microsoft-s-kings-of-bloat.html
- [3] https://laptopretrospective.com/laptops/wirths-law-and-the-story-of-fatware/
- [4] https://www.computer.org/csdl/magazine/co/1995/02/r2064/13rRUwInv7E
- [5] Moore's law
- [6] pip dependency resolution: https://dublog.net/blog/so-many-python-package-managers/
- [7] uv optimizations: https://nesbitt.io/2025/12/26/how-uv-got-so-fast.html
- Cloudflare: https://blog.cloudflare.com/dns-cache-memory-optimization-1111/
