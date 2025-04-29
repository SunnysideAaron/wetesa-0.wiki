This wiki is about Wetesa the idea. For documentation on Wetesa-0 see the [readme.md](https://github.com/SunnysideAaron/wetesa-0/blob/main/README.md) and [docs folder](https://github.com/SunnysideAaron/wetesa-0/tree/main/docs).

# Wetesa

2024-04-28 OK. First pitch didn't work. Didn't quite communicate the idea well enough. I got to re write this. But not today....

more complex the tech stack and architecture the more necessary.
maintain in parallel with project as documetation, traiing, testing upgrades / new libraries




**W**orking **E**xample **Te**chnology **S**t**a**ck

The idea is fairly simple. Create a separate repository that contains the complete technology stack for a project with just enough code to demonstrate it all working together. Do include architecture. Do include [decision records](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions). Don't include the projects business logic.

## Wetesa Principals

- Fully Working Code
  - Code snippets aren't good enough.
- Decision Records
- Complete tech stack with all dependencies.
  - Code should demonstrate how to use dependency
    - Simply importing a dependency isn't enough.
  - Decision record on why a dependency is added. 

## Why Wetesa?

- Easy tech stack reuse.
- Clearly documents and demonstrates the technology stack without the overhead of a massive code base. Making learning easier.
- Test and discuss new dependencies easier.
- Sharing and discussing how dependencies work together.
- Testing and demonstration of difficult bugs. For those very radically special bugs that can be reproduced but you don't know how to fix yourself. :-)
- A project can be closed source but your tech stack open source. Having a Wetesa would allow collaboration, demonstration, or help on bugs without giving away the special sauce recipe.
- AI. Having working examples to point AI at can simplify things. If your Wetesa is open source but the project is closed source this might allow a team to use AIs that they otherwise couldn't.
- I'm sure there are many other uses!

## Known Wetesas

It would be cool if this was a database someday. Something like docker hub. For today, feel free to add your project here and create a [Discussion](https://github.com/SunnysideAaron/wetesa-0/discussions/categories/other-wetesas) for it.

- [Wetesa-0](https://github.com/SunnysideAaron/wetesa-0)
  - The very first Wetesa!
  - Go, PostgreSQL, pgx

## Similar ideas

- [Stackshare](https://stackshare.io/)
- Github templates
- LAMP stack

To be honest I keep thinking someone somewhere in the world must have already had this idea. So far I haven't found it. There are plenty of similar and adjacent ideas but I haven't found the whole thing baked together yet. If someone knows of this idea in use please tune me in.