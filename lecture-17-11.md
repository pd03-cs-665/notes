# Lecture 17/11

## Refactoring

> my question box
> - When should I just rewrite the whole component vs refactor? ("Rewriting" the whole component is still considered refactoring. Create new component and plan for substitution)
> - How do we know that we over-engineered something?
> - How do I manage disagreements with whether or not this code is "healthy"
> - When to diverge from "best practices"?
> - Ship of theseus vs refactoring
> - How to refactor as a team?

Improving internal structure of code without changing its external behavior

If it works, why do it?
- improve design
- code easier to read
- code easier to maintain
- reduce technical debt
  - debt of some things to clean it up
  - put it off "for later" and never gets done
- make it fun as developers to work on it

How do we get it done?
- Small, safe changes
- common simple changes:
  - renaming variables, write it so it is self-documenting
  - extract repeated code into reusable methods or classes
  - remove redundant or dead code
  - simplify complex logic and structure

Why do we factor?
- clean code is cheaper to work it
- make code easier to understand
- reduce future development time and cost
- improve reliability
- keep the codebase healthy over time

Goals for refactoring
- speeds up development
  - standardizing good practices...
- helps debugging
- helps analyze performance
- increases productivity
- improves performances

Refactoring may reveal bugs, but bug fixing is a separate activity

Don't optimize too early, get something working and then decide if it should be improved
- why optimize if you're gonna have like 10 users

When to refactor?
- Code works
- Tests are passing
- Code smells or design problems
- **Refactor after behavior is stable, not while you are still figuring out what the code should do**
- it is clean up work

Refactoring requires judgment
- this is when experience becomes a benefit
- use tests to protect behavior
- choose technique based on specific code smell
- expect tradeoffs and multiple valid solutions

Should always be the one driving and deciding where to go, not where the company takes you. Be intentional.

Tips:
- build new components alongside existing one
- plan for replacement
- test new stuff thoroughly
- delay changes to existing components until necessary

### Code smells

Warning signs that a refactor is needed

**Bloaters**: code that has grown too large, long methods or large classes
- 50 lines per method as rule of thumb
- Large classes hard to work with
- Long parameter list: too many cases on if a param is missing/not handled, solution is to pass an object probably
- Primitive obsession, using primitive values where small objects would be clearer
- Rule of thumb: **Objects should have both attributes and methods**
- Data clumps 

**Object-orientated Abusers**: Poor use of OOP concepts, such as misused inheritance
- inheritance should be the last resort
- has-a is more powerful than is-a
- switch statements :red-flag:
- temp fields for calculations
- Refused Bequest: inheritance happens, but barely uses most of them
- Alternative classes with different interfaces, same class but has identical methods

**Change Preventers**: Code where one change forces many other changes
- shotgun surgery: single change to multiple classes
- divergent change: add a new feature, but need to change many unrelated methods and classes, many changes are made to a single class
- parallel inhertiance hierarchy: having to make many subclasses

**Dispensables**: Unnecessary code
- lazy class, the more classes we have, the worst off we'll be
- data class, class with only fields, true poewr of obejcts is that they can contain behavior types or operations on their data

**Couplers**: Excessive dependancies
- feature envy: method accesses data of another object more than its own data. why not just have that method on the class?
- inappropriate intimacy: one class uses the internal fields and methods of another class
- message chains: a series of calls a -> b() -> c() -> d()
  - excessive dot notations of methodA().methodB().methodC() etc.
  - 3 methods is max, rule of thumb
- middle man (facade): a class that performs only one action, delegating work to another class, why does it exist? remove it!

Incomplete Library Class
- external library is helpful, but is missing certain features
- create a local extension
- this is a coupler, to let us know we are depending on an external library

### Big Refactorings

**Tease Apart Inhertiance**: when a lot of repetition happens, use aggregation (composition) instead of more inheritance
- ex. a field for "status" on Employee class instead of making subclasses for each type of employee

Benefits:
- no fragile base class
- prevent tight coupling

**Convert procedural design to objects** (ex. Pascal being super procedural)
- move functions into encapsulated objects

**Separate domain from presentation** aka separation of concerns
- ex. move HTML displays out of object data

**Extract Hierarchy** create clear hierarchies in code

**Dealing with Generalization**: replace type code with subclasses
- pull up method: add shared field to parent class
- push down method: base class method not used by most subclasses
