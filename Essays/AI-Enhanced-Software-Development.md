# AI-Enhanced Software Development

Open-source collaboration grew up around a simple loop. A contributor wrote a small change by
hand and opened a pull request. A mentor read the code and commented on it. The contributor
learned from the comments, and the project improved a little. Most of our processes and
contributing instructions still assume this loop. With AI writing most of the code, the loop no
longer works, and we need to adapt.

## Why the old process fails

The first problem is volume. A contributor with an AI assistant can produce several pull requests
in the time it used to take to write one. The number of mentors has not grown, and they do not have
the time they need to read a change carefully. Review has become the bottleneck.

The second problem is that the review has lost its purpose. Commenting on code line by line made
sense when the contributor had written those lines and would write better ones next time. When
an AI wrote them, the contributor usually forwards the mentor's comments to the AI and submits
whatever comes back. The mentor spends scarce time, and the contributor learns very little.

The third problem is that small incremental pull requests suit humans, not AI. A person keeps
the codebase in their head from one task to the next. An AI has to read a significant part of
the code again for every task, so a series of ten small pull requests pays for almost the same
context ten times. Asking for the ten tasks at once loads the context once.

This matters for quality as much as for cost. An AI that is given one small task knows only that
task. It will produce something that satisfies it, and that may get in the way of the next task,
which it has not been told about. An AI that is given the whole set of requirements can design a
solution that satisfies all of them.

Birds and airplanes both fly, but in very different ways, and nobody insists that airplanes flap
their wings. Humans and AI both write code, also in very different ways, and it makes just as
little sense to insist that AI follows a process designed around the limits of humans.

## What we want instead

We want contributors to be able to contribute a lot at once, without waiting in a review queue.
Instead of sending small improvements to an existing codebase one by one, a contributor should
be able to fork a project and submit a fully polished version of it. Instead of discussing an
idea for a new project and then implementing it in increments, a contributor should be able to
submit an entire working prototype.

The role of mentors changes accordingly. Less of their time goes into reading code, and more
goes into what an AI cannot do for the contributor: helping to plan, helping to write better
prompts, choosing well among the options the AI recommends, creating skills that steer the AI in
the right direction, and making sure that the final product is really polished. What a
contributor learns from this is how to direct AI to build good software, which is the skill that
now matters.

## The experiment

We will try this out in a set of repositories dedicated to incubating projects, one per kind of
software:

- [Incubator-MobileApps](https://github.com/AOSSIE-Org/Incubator-MobileApps)
- [Incubator-ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps)
- [Incubator-DesktopApps](https://github.com/AOSSIE-Org/Incubator-DesktopApps)
- [Incubator-Libraries](https://github.com/AOSSIE-Org/Incubator-Libraries)
- [Incubator-LLMs](https://github.com/AOSSIE-Org/Incubator-LLMs)
- [Incubator-SmartContracts](https://github.com/AOSSIE-Org/Incubator-SmartContracts)
- [Incubator-ResilientInfrastructure](https://github.com/AOSSIE-Org/Incubator-ResilientInfrastructure)
- [Incubator-Other](https://github.com/AOSSIE-Org/Incubator-Other)

Each of them accepts whole projects, of two kinds: novel prototypes; and new, more ready-for-users, better versions of our
ongoing projects. Every contributor works in a folder of their own, so
nobody waits for anybody else, and a submission is judged as a product: does it work, is it
useful, is it finished? A submission comes with screenshots, a video, and the prompts that
produced it, so that others can learn from how it was made. The most promising projects can then
graduate into repositories of their own (see [Project Statuses](../ProjectStatuses.md)).

Freedom to submit a lot is not an invitation to submit anything. Because generating a project
has become easy, a project that was merely generated has little value. What we are looking for
is the part that is still hard: a good idea, careful direction, testing by a person who actually
uses the result, and polish. Projects that are straightforward AI output will be treated as spam.

## Collaboration still matters

Working in a folder of your own does not mean working in isolation. What needs to change is how we
collaborate, so that nobody has to wait for anybody else. Share your plans and progress in public,
try out each other's projects, exchange ideas, prompts and skills, and join forces when you are
solving the same problem.

Listen to users too. Release a small but polished version early, let the people it is meant for
try it, and let their feedback decide what to build next, or whether to continue at all. An AI
can build almost anything you ask for, but it cannot tell you whether anyone needs it.

## Pull requests are still welcome

None of this abolishes pull requests to our existing projects, especially to those that are
already live. But pull requests no longer need to be the only way to contribute, and nobody
should open them just for the sake of contributing. A pull request is the right tool when there
is a clear bug to fix or an improvement that people really want. Telling an AI to inspect a
codebase, find issues and generate a batch of pull requests is a poor use of the contributor's
time and of the mentors' time.

## In a nutshell

Less waiting and less line-by-line reviewing. More prototyping, more new ideas, more feedback from
users, more helping each other, and more projects ready for users. All of it powered by AI.
