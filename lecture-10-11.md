# Lecture 10/11

## Architecture & Frameworks

**Software architect**: do not do actual building, from high-level make sure things are built as expected
- if your team doesn't have one, imagine you are an architect and how it will grow, wear different hats
- bigger teams at enterprise level, this role is helpful

Frameworks <3
- don't learn them all, learn the ones you like
- obtain the fundamentals, same ideas in all frameworks

### Software architecture

What is it? High-level structure of a system and major design decisions around it.

Defines:
- main components of system
- how they communicate
- how data moves through the system
- how system is organized and deployed

Idea of being able to swap databases any time? How often does this really happen?

High-level design:
- usually prev-developers, good to have enough context
- system-wide structure
- key technical decisions

Different from detailed design w/ implenmentation details + uml class diagrams

### Frameworks

Reusable structure for building certain kinds of software

i.e. repeated CRUD operations, authentication, displays, etc.

Then customize unique pieces on top of framework

Should you build it yourself or find an existing project?

If we build it ourselves:
- (CON) Always optimistic about "if we did it ourselves" vs just using a framework
- will it be well tested?

If we find an existing project:
- No community, how active is the project?
- Is it backed by a few guys?

Too much magic, we don't know what its like under-the-hood anymore
- need to know how it works to break it / bend it towards our needs
- know the rules to bend it and justify it, do things intentionally

Opinionated frameworks: can you bend the rules?

T-shaped skill. Have a niche: web dev, ml, ai, android, etc. know what you like.
- Broad part of the T (the top), its everything you have to know and all the requirements. Be familiar with anything, but keep your niche in mind.

> Fun story:
>
> Java was big in 1995. Will apparently make you a lot of money. ECMAScript was made in a few days. It was called javascript because of bandwagoning... would get some momentum. Apparently the developers hated each other. JS is respectable now.

If you like something but making a lot of money, then what... you'll burn out

IMPORTANT: why frameworks? **REUSABLILITY** as solution for common problems!
- learn what already works well

### Requirements to Architecture to Detailed Design

Not always asking for "cool", should be "what should the system do"

Can always go back and change things once detailed design / implementation happens

Design by Decomposition
- Coad-Yourdon design approach that breaks a system into smaller, manageable modules
- breakdown problem into smaller problems
- reusable, testable, estimate and size better, sense of achievements

Ex. system can be packages like:
- Problem domain package: what business logic is needed?
- Interface package: how will users and systems interact with the software?
- Data management package: where will data be stored? how will it be retrieved?
- Task management package: how will workflows and activities be handled?

Frameworks handle most of the stuff above.

Models (i.e. UML diagramming) shows different views of the same system
- use different models! use-case model, class model, data flow model, state model
- use-case models (describes behavior) are the first to start becoming stale
- data flow models: especially important for FE models, where is source of truth? when data in one component, what changes should trigger?
  - redux mentioned! deals with data management across components

> AJAX was founded by mistake by Microsoft (what isn't) while doing web-based Outlook. Want to make calls w/o refreshing browser.
> This isn't referred to as AJAX anymore, its just a thing.

React talks
- components are self-encapsulating w/ its own CSS, HTML, and JS
- apparently that used to be frowned-upon and considered spaghetti code
- ASP, JSP??

## MVC (Model-View-Controller) Paradigm

Separation of concerns for data, user interface, and control logic.

Re-using the same view is very powerful
- ex. Spotify view for top 10 albums can be reused for top 5, bottom 10, etc. etc.

Model: represents app data and business logic to operate on that data. responsible for data consistency and integrity

Controller: intermediate between model and view. receives user input via the view and updates the model
- ex. a route PATH and HTTP verb, which is mapped to controller.

View: what the user sees. should be dumb, be very good at displaying

There's also MVP and MVVM as alternatives to MVC

Patterns used:
- observer for models
- strategy for controller
- composite for view user interface

Cool site: https://todomvc.com/
- shows same site in a bunch of different frameworks

Dependency injection (DI) mentioned, cool design pattern!
- definitely want to look into this
