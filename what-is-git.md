# What is Git?

Git is a distributed revision control system that focus on speed, data integrity and with support for distributed,
non-linear workflows.
It is currently one of the most widely adopted version control systems for software development.

## What makes it special?

- Strong support for non linear development: It provides easy branching and merging and is fully equipped with visualization
tools compatible with the non linear development.
- Distributed development: each developer has its own local copy of the entire repository, and therefore the history of the development.
- Compability with existing systems/protocols
- Efficient handling of large projects
- Cryptographic authentication of history
- Plugable merge strategies: it has multiple algorithms to detect and resolve the merging conflicts.
It terminates with a manual fix, in case all the existing algorithms are not efficient for the problem.
While using Git you may face different merge strategies:
  - recursive: default when pulling or merging one branch. It is a variant of the three-way-merge algorithm
  - resolve: three-way-merge algorithm
  - octopus: default when merging more than two heads

## What does Git mean?

Linus said:
> I'm an egotistical bastard, and I name all my projects after myself.
>
> First 'Linux', now 'Git'.

('git' is British slang for "pig headed, think they are always correct, argumentative").

Quoting again Linus:
> "git" can mean anything, depending on your mood:
> Random three-letter combination that is pronounceable, and not actually used by any common UNIX command.
> The fact that it is a mispronunciation of "get" may or may not be relevant.
> Stupid. Contemptible and despicable. Simple. Take your pick from the dictionary of slang.
>
> "Global information tracker": you're in a good mood, and it actually works for you. Angels sing and light suddenly fills the room.
>
> "Goddamn idiotic truckload of sh*t": when it breaks

## Service providers

Git is a distributed version control, therefore can be used as a server out of the box. It is free software distributed under
the terms of the GNU General Public License version 2. This means that you can setup your own Git server. There are several
self hosted Git servers:

- [Gogs](http://gogs.io/)
- [GitLab](http://gitlab.com/)
- [Gitorious](http://gitorious.org/)

Nevertheless there are at least two service providers with free tier (as well as paid):

- [Github](http://www.github.com)
- [Bitbucket](http://www.bitbucket.com)
