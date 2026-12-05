# Comments

Code says what it does. `docs/decisions/<topic>.md` says why an area works the way it does. A comment holds only the why that has to sit on one line, because someone editing that line would get it wrong without it:

- code that looks wrong but is deliberate;
- a workaround, with the upstream issue or link;
- where a constant comes from, or its unit;
- an order that matters.

One line where possible. Never what or how the code does it, its history ("was X", "fix for #123": git and the regression test hold that), commented-out code, or a decision about a whole area (that's the topic's decisions file; don't copy it into the code). Doc comments on a published package's public API follow the project's convention.

Existing comments that only restate the code: remove them in lines your change touches, and leave the rest alone.
