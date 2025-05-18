This wiki is about Wetesa the idea. For documentation on Wetesa-0 see the [readme.md](https://github.com/SunnysideAaron/wetesa-0/blob/main/README.md) and [docs folder](https://github.com/SunnysideAaron/wetesa-0/tree/main/docs).

# Wetesa

**W**orking **E**xample **Te**chnology **S**t**a**ck

The complexity of software projects is constantly increasing for a variety of reasons:
- Dozens or even hundreds of dependencies.
- A myriad of architectural decisions.
- Hundreds of thousands of lines of code (if not more).
- Uniqueness of the technology stack and architecture of every project
- The developers have different training and experience. 
- The rapidly changing nature of our industry and the industries that use our products.

It is increasingly challenging to understand the interplay of dependencies and architectural decisions within large projects. A Wetesa will help developers by providing a simplified snapshot of how and why a project is put together.

A Wetesa is a separate source code repository that is developed alongside the main project’s repository. The Wetesa is a working example of how your project works. The example should be functional, complete, and not just code snippets. Each of the project’s dependencies (technology stack) and architectural decisions are documented using ADRs ([Architectural Decision Records](https://adr.github.io/)). Each dependency and architectural decision should be demonstrated in the Wetesa. The main project’s business logic is not included.

The value of documenting architectural decisions is well-established, as discussed in Michael Nygard's '[Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)'.

The more complex a project, the more useful a Wetesa becomes to the team. 

## A Wetesa can be used for

- Documenting and demonstrating the project without the overhead of a massive code base.
- Quicker onboarding and learning a project.
- Initial development can be significantly sped up since decisions can be discussed, demonstrated, verified, and rejected or agreed to with a minimum of code.
- Easy technology stack reuse.
- Easy [Architectural Decision Record](https://adr.github.io/) reuse.
- Testing and discussing new changes before committing down a path. 
- Sharing and discussing how dependencies work together. Within your team, company, and even the whole world.
- Testing and demonstrating difficult bugs. For those very special bugs that can be reproduced but you don't know how to fix yourself.
- A project can be closed source but the Wetesa open-source. Having an open-source Wetesa allows collaboration, demonstration, and help on bugs without giving away your intellectual property.
- Help with leveraging AI in the main project. Having working examples to point AI at can simplify the AI context. If there are concerns with sharing the main project’s code it is possible to give just the Wetesa. 

## Similar ideas

- [Stackshare](https://stackshare.io/)
  - Share and discuss technology stacks. 
  - Does not provide example code, ADRs, or provide a complete technology stack with all dependencies.
- Project templates, skeleton projects, Github templates, etc.
  - May or may not be fully working code. Technology stack may or may not be listed. Dependency lock-in. Lack of ADRs. Designed to start a project but not maintain over time. Thus, lacks documentation of future decisions.

## Nothing new under the sun

The concepts are fairly simple. Individually none of the ideas are original. It is the combination of the different practices that make creating a Wetesa for a project a new idea. To be honest I keep thinking someone must have already had this idea.  While there are plenty of similar and adjacent ideas I haven't found all of these ideas used together and given a name yet. If someone knows where these ideas are all used together, please let me know as I would like to start contributing my own work to those communities.














The idea is fairly simple. Create a separate repository that contains the complete technology stack for a project with just enough code to demonstrate it all working together. Do include architecture. Do include [decision records](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions). Don't include the projects business logic.

## Wetesa Principals

- Fully Working Code
  - Code snippets aren't good enough.
- Decision Records
- Complete tech stack with all dependencies.
  - Code should demonstrate how to use dependency
    - Simply importing a dependency isn't enough.
  - Decision record on why a dependency is added. 
- Architecture decisions demonstrated.

## Known Wetesas

It would be cool if this was a database someday. Something like docker hub. For today, feel free to add your project here and create a [Discussion](https://github.com/SunnysideAaron/wetesa-0/discussions/categories/other-wetesas) for it.

- [Wetesa-0](https://github.com/SunnysideAaron/wetesa-0)
  - The very first Wetesa!
  - Go, PostgreSQL, pgx