Upcoming agenda items for the fortnightly Mirage calls.  
Notes from previous calls are at
https://mirage.io/wiki/#Weeklycallsandreleasenotes

Calls are open to all and announced on the [mailing list](http://lists.xenproject.org/cgi-bin/mailman/listinfo/mirageos-devel). Dates listed here should be considered provisional.

------ 

#### 4 May ####

**Releases:** 

* Release of 2.9.0 - mirage command-line tool (improving tooling around logging)  
  - extension of the work started by Thomas Leonard at MirageOS hackathon and Drup's comments  

* mirage-net-xen releases and implications 

* OCaml 4.03 porting progress and flambda tests

**Updates:**   

* Mirage-dashboard update:  
  - mirage-dashboard update - now has a homepage, json and cli app. Hoping to wrap in own unikernel soon. http://rudenoise.github.io/mirage-dashboard/

* Canopy: Engil worked on improving CSS, bugfixes and PR reviews

* Solo5 Release - gone well?

* Security

**General:**  

* Information retrieval  
  - OCaml Labs wiki ocaml.io: short blog updates pointing to larger/maintained wiki pages. Not taking over mirage.io but will link to relevant ocaml-mirage related projects/updates.  
  - mirage.io  
  - unikernel wiki? To account for non-ocaml specific updates/projects  

* Blog posts:  
  - Hackathon blog post - Mindy - going on mirage.io? Waiting on one final post  
  - Pre-OSCON mirage post for Hacker News... AFL? HardCaml?  
  - HardCaml blog added to ocaml.io  
  - blog post re. improved logging? Thomas G and Thomas L? (see below)  
  - are we going to link to others' blog posts e.g . Arnaud http://abailly.github.io/posts/mirage-os-newbie.html  

----

#### 20 Apr ####

* Information retrieval

* Quality and Test
  - Bulk builds
  - Bytecode-only tests status
  - flambda 4.03 testing

* Improving errors and logging
  - Logs vs error handling support - separated and merged?
  - Solo5 status - released :)
  - EC2 status - STARTED https://github.com/mirage/mirage/pull/497

* Missing strtod
  - Annoying bug https://github.com/mirage/mirage-platform/issues/118

* Mirage 2.8.0 release with tcp/ip

* Hackathon blogs
  - Got various trip reports/blog posts from members - thanks!

* Libraries
  - mirage-dashboard some progress. Hannes set up an account to watch Mirage-related projects on GitHub in the meantime
  - canopy status - has language specific highlighting and RSS. Tags?
  - ARM images for Alpine Linux status
  - camlp4 - any remaining libraries?
  - mirage-rump port started?
  - topkg status?

* ocaml-git and irmin new release?

* SSL expiration - switch to letsencrypt?

#### 6 Apr ####
- about those calls (information retrieval) http://lists.xenproject.org/archives/html/mirageos-devel/2016-04/msg00006.html
- Quality and Test
   - bulk builds: Needs volunteer to work on nice HTML
   - status of Bytecode-only tests for each PR
   - any 4.03 (flambda) experience/testing?
- Improving errors and logging: [http://canopy.mirage.io/Posts/Errors](http://canopy.mirage.io/Posts/Errors) (@talex5)
   - How to merge before bitrot
   - Adding Logs support requires changes in Functoria (https://github.com/mirage/functoria/pull/55)
   - https://github.com/mirage/mirage-dev/pull/107
   - solo5 status?
   - rumprun bitrot https://github.com/mirage/mirage/issues/524
- status EC2: ignore command line https://github.com/mirage/mirage/pull/497
- missing strtod https://github.com/mirage/mirage-platform/issues/118
- libraries
   - mirage-skeleton now executes built unikernels (and something is broken?)
   - tcp/ip: icmp module type https://github.com/mirage/mirage/pull/523 https://github.com/mirage/mirage/pull/531 https://github.com/mirage/mirage-tcpip/pull/193 https://github.com/mirage/mirage-tcpip/pull/197 (@yomimono)
   - Canopy status (user-provided markdown data) -- (now with tags and feeds!?) -- make a plan to move mirage.io to canopy?
   - Dashboard status (git repo overview)
   - arm images (Dave Tucker working on Alpine-based image which may remove maintenance burden of large image)
   - camlp4: release cstruct-2.0 (ppx only)?
     - related: `cow.syntax` appears to have gone, is there a functional equivalent to port all that content to?
   - syslog reporter for logs library (@verbosemode @wiredsister)
- Unikernel install party
   - ideas about applications: deployment matrix? EC2? home router?
- MirageOS end-of-year review