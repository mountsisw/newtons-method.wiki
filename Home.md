Welcome to the Newton's Method wiki!

Right now, the project is a single web page with embedded JS.  Great for portability, not great for on-going maintenance.  Tonight, we change this.

We are converting the code to a public repo so others can see our work.  We are also refactoring, first to TypeScript, then to multiple smaller classes.  We'll build a bit of a plug-in architecture so new types of formulas, not just simple polynomials, can be visualized.  We'll also give users more control.

Shorter term tasks:
- Convert to TypeScript
- Refactor into better classes
- Determine roots when not known ahead of time

Building / porting:
- Automate typescript builds in VSCode (maybe)
- Test in other browsers and add porting scaffolding (Edge, Safari, Silk, and Firefox)

Longer term:
- Let users choose their equations
- Let users review prior creations in a gallery
- Let users zoom in to create new pictures
