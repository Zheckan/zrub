# Product taste

How to think about a product while you build it: what to make, what to leave out, how to judge whether it is good, and how a team keeps it good. Read it before you design or change a feature, a page, or a control, and whenever you choose between two ways to build something.

**Linear is the example, not the product.** The examples in this guide come from Linear, a company that makes an issue tracker. Its designers and engineers, Andreas Eldh, Yann-Edern Gillet and Adrien Griveau, described their work in [Behind The Scenes Of Linear's INSANE Design](https://www.youtube.com/watch?v=icRjQePEa_A) (_Behind the Product_, Nov 2026). The product you are building is the one in this project. Read each Linear example for the reasoning behind it, then decide what that reasoning means here. Linear's specific choices, such as a hidden due date or a game in an empty inbox, show the reasoning at work, and this product makes its own.

This guide is written for products people use through an interface, such as web, mobile, and desktop apps. In a CLI or a library, apply the parts on opinions, defaults, speed, and output to its commands and API. The parts on menus and motion rarely apply there.

The project's product doc, `docs/product-principles.md`, records the opinions this product holds and where it departs from this guide. That doc wins when the two disagree. [The project's product doc](#the-projects-product-doc) says what goes in it.

## Deciding what to build

### Hold an opinion about how the work should be done

Every tool teaches its users a way to work, whether or not its makers chose one. Choose it on purpose. Linear describes its product as a tool that quietly says how work should be done, not one that only records it.

Listen to users closely and often, and still treat what they ask for as evidence, not as the spec. People asked Linear for due dates on everything and for several assignees per issue. Linear thought both make work worse, so in Linear a due date stays hidden until someone sets it, and every issue, project and initiative has exactly one person responsible.

When a request arrives, ask what it says about how people work, decide how they should work, and build for that. Write the opinion and its reason down where the next person will find it.

### Make the right way easy and the wrong way quiet

An opinion does not need a ban. Keep the discouraged path possible and make it cost a little more: one more click, a place in a menu, hidden until used. People drift toward whatever is easiest, so where a control sits changes how a whole team works.

### Shape behavior through the interface

The form of an input decides what people put in it. A small box gets a few lines, and a tall one gets an essay. A template gets its blanks filled in, and an empty box gets what the writer actually thinks. A structured value, such as "on track" or "at risk", lets a reader scan a hundred items, and free text lets them understand one.

Before you add an input, decide what people should write in it, how long it should be, and who reads it and how many they read. Then size and shape the input to match.

### Give everything one owner

Work with several owners has none. Unless there is a stated reason, give each thing that someone must act on exactly one responsible person.

### Build for the person doing the work

Older issue trackers served the manager, and everyone else reported into them. Linear reversed that, and for years its tagline was "the issue tracker you'll enjoy using". Design each screen for the person whose work it is. A feature that exists so someone can watch others needs a strong reason, and it must not make the watched person's day worse.

Make small contributions cheap and visible. A small fix matters as much as a large feature, so a product that makes small things easy to record and finish gets more of them done.

### Know what kind of product it is

A two-minute AI prototype of a product in your category has every feature and none of the opinions. What makes a product real is knowing what it is for, and that decides its tone. A habit tracker wants sounds, streaks and rewards, because the satisfaction is the point. A work tool wants calm, because the work is the point.

Fun still has a place, where it costs no work. Linear hides a game in an emptied inbox, and made it hard on purpose so people lose fast and go back to work.

### Ship when it is good

Nobody is waiting for your next feature. Shipping something pleasant a little late beats shipping something half-built on time. When scope and quality collide, cut scope or move the date, and leave the quality bar where it was.

## Judging quality

### Quality is thousands of small decisions

No single detail makes a product good. Think of a menu that follows the pointer, a tooltip that names its shortcut, or a picker that remembers where you were. Each alone is close to invisible, and most users notice only one or two of them. Spread across a whole product, they make people feel respected, as if someone thought about this exact moment for them. They may never say why they prefer the product. Big features can win a market, and small details are why people stay in a tool they use every day.

So treat no detail as too small to get right, and expect to spend an hour on one that people meet a thousand times a day.

### Trust what you expect as a user

Before deciding how something should behave, do the action yourself and notice what you expected. The expectation is usually right, and the product should meet it. Ask what the person is trying to do at that moment, not only what they clicked.

Small examples of reading intent:

- After one tooltip appears, the next appears at once, because the person is now exploring.
- A menu grows from the control that opened it, so the eye stays in the same place.
- In a list where you toggle items, an item stays where it is until the list closes, so you can undo a mis-click without hunting for it.

### Fix the base before adding to it

If the everyday basics don't work, a new feature is built on sand. Before adding something, check that what people already use every day works well, and fix what doesn't first.

### Speed is part of quality

For a tool people use all day, a delay is like a pen whose ink appears a second after the stroke. An instant response is what makes a product feel like part of your hand.

Speed comes from architecture, so decide it early. Linear's first months went into a sync engine that keeps the data on the person's machine, so most clicks never wait for a server. You may not need that, but you need the same result: show a change before the server confirms it, load what a click will need when the person shows intent, and keep nothing on screen that exists only because something is loading.

### Animate only with a purpose

Knowing what not to animate matters more than animating. Motion has to explain something: where an item went, where a panel came from, that an action worked. Animate everything and the interface becomes a Christmas tree. Animate only what needs it, and those few moments read clearly.

### Invest in a few fundamentals

A product feels coherent when its parts come from a few shared systems rather than thousands of separate choices. Linear names its data layer, its single system behind actions and shortcuts, and its themes, where three inputs (background, accent, contrast) derive every color. Before that, each theme needed nearly a hundred values set by hand.

Prefer a system to a list of values. A good system makes the consistent choice the default one. It also gives people freedom within limits, since unlimited freedom lets them make it ugly.

## Working this way

### Use what you build

The best products are built by their own users. Use what you build for your real work, every day, and you notice what is broken or missing before anyone reports it. Linear's early product had only what its team needed to build Linear, and once the whole team used it, feedback arrived faster than they could read it. If you cannot be your own user, get as close to your users as you can.

### Train your eye

Taste is a skill, and it improves with practice. For about two years Linear ran a weekly session in which every engineer shipped one quality fix. At first finding one was hard. That difficulty was the training.

Give everyone the right to push a change they believe in, and celebrate small fixes as much as new features.

### Explore by building

When the right design is unclear, build several versions and use them, rather than picking one from a mockup. Linear built five directions for code review, moved one button through many places, and tested some of them in production with its own team. Sheer volume of exploration is how they reach quality.

Keep looking for the one idea that makes the feature distinctly yours, and wait to ship until you have it. For Linear's code review it came from a hackathon: a summary that groups a change into readable sections, so a reviewer reads the story of a change before its files.

### Treat quality as the strategy

For Linear, quality is why people choose them in a crowded market, so they work at it all the time, not when there is time left over. If quality is your product's edge, budget for it like any other feature.

### Give new technology the same care

New capabilities, such as AI agents, need the same thinking as everything else, not a chat box bolted on the side. Ask what is immediate, and what the person needs to see and control. Show what an agent changed and let people undo it. Translate output back into intent, so a person reviews what a change means before how it was written. Separate what matters from noise, such as generated files and tests, so the size of a change reads honestly.

## The project's product doc

This guide holds the reasoning, and `docs/product-principles.md` holds the project's answers. Read that doc first. Create or update it when someone asks, and when a change settles a product question it doesn't answer yet.

It holds three things:

- **Opinions.** How the product expects people to work, each with its reason. For example, every open task has one owner, because work with several owners has none.
- **Departures.** Where the project differs from this guide, and why. A departure without a recorded reason is an open question, so settle it before building more on it.
- **Checks.** What a change must meet in this project, concrete enough to answer yes or no: the shared components to build on, the tokens and timings to use, and the screen sizes to test.

Write down what the project has decided, and link to this guide for the reasoning instead of copying it. When a decision is missing, ask the person, or list it in the doc as an open question.

## Questions before you finish

- What opinion does this change hold about how people should work, and where is it written down?
- Is the path we want people to take the easiest one?
- Who is the one person responsible for each thing this creates?
- Whose work does this serve, and does it make their day better?
- What did I expect when I used it, and does it do that?
- Does anything make the person wait, lose their place, or redo work?
- Does every motion explain something?
- Does it reuse an existing system, or did it add one-off values?
- Did I use it for the real job, on the real screen sizes?
- What small flaw did I notice nearby, and did I fix it or record it?

## Running a product taste pass

A product taste pass reviews a change or a page against this guide and the project's product doc. Run one when someone asks for it.

1. Set the scope. Use the current branch's changes unless the person names a page, a feature, or a pull request.
2. Read `docs/product-principles.md`, if it exists, and this guide.
3. Use what is in scope as its users would. Run the product, do the real task, and try the screen sizes the project supports. If you cannot run it, review the code and say so in the report.
4. Answer every question in [Questions before you finish](#questions-before-you-finish), and every check in the product doc, for what is in scope. Back each answer with evidence: a file and line, a screenshot, or what happened when you did the action.
5. Fix the small flaws inside the scope, such as a missing tooltip or a one-off color value, unless the person asked for a review only. Leave larger ones for the person.
6. Report each finding with its evidence, the question or check it fails, and whether you fixed it. List any opinion the change implies that the product doc doesn't hold yet, for the person to decide.

The pass is done when every question and every check has an answer with evidence, or a stated reason it doesn't apply.
