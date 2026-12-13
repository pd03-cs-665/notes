# Lecture 01/12

## Refactoring (cont.)

Design for change, not just for today
- for constant changes, less about requirements today
- one feature breaks unrelated code (bad)

SOLID review
- single resonspibilty
- open/closed
- liskov substition principle (is-a relationship)
- interface segregation principle (prefer smaller interfaces)
- dependency inversion principle (decoupling)

## Test-Driven Development (TDD)

definition: the loop of a failing test, smallest amount of code to pass it, then improve design

test is the first to go during budget cuts
- if we do the tests first, it doesn't get removed

documentation is the first to go stale. tests can be documentation, since its always running and passing

tests should always be automated

small changes >>> less we have to manage

if code is hard to pass, then something is wrong

improving design test = clean up both code **and** tests

Benefits:
- Keep each step intentionally small bc modularity
- Earlier bug detection, regression issues surface quickly, test suite is part of the workflow not an afterthought
- build confidence to refactor
- executable documentation

Short repeating development cycle Red (test fails) -> Green (test passes) -> Refactor (make code better)

How can we test something that doesn't exist?
- break requirements down to smaller pieces
- make it compile, but keep it red

Great test code != great application code
- repetition in tests is better
- long descriptive test names OK
- avoid abstraction
- literal values are more readable
- but copy + paste still bad, use setUp function

Qualities of good unit tests
- all tests run independently
- each test tests one thing
- mock / isolate of external deps
- names are meaningful
- fast, can be ran as often as possible

Bad tests:
- hard to read

Good supplemental book: Test-Driven developement by Kent Beck

When not to use TDD:
- rapid prototyping
- UI-heavy or experimental features
- one-off scripts

Extreme programming: I type and you tell me what to type
- pair programming basically
- everyone owns the code
- we do not code like this. (coding w someone watching)
- i guess there are benefits

## Final exam

On paper, in-person

Yes cheatsheet

Not timed

no uml diagrams, no junit tests

10 questions, each 10 points or so

Some essay based questions (40/60)
- ex. you have this scenario, what would you do
- what are some similarities between two designs?

Some questions require reviewing code, some involve writing pseudo code

OOP:
- polymorphism
- encapsulation
  - keeping attributes private, getter/setter is public
- abstraction
  - hide complexity
- inheritance
- interfaces
- abstract classes

No "definition of this" questions (too easy), more like show examples, whats the problem here, whats different, when will this be used, why is this important, etc.

Final project: design pattern doesn't have to work out, as long as you can say pros and cons

Remember **intention** of design

Will ask for one that is the best fit (of course! not either would work)

Strategy pattern
- horizontal code sharing between siblings, not parent child
- change algorithm at run time (punchline)

Observer pattern
- one to many
- notification attention

Other topics: refactoring, code smells, libraries + frameworks

refactoring probably the hardest

code smells: know why you are refactoring
