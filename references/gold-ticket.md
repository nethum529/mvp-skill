# Gold-standard ticket

Match this shape exactly. Note what it never does: no framework names, no file paths, no suggested approach.

---

## 1.1: Seed a realistic fixture semester

**Context**
The app starts from an empty local database, so a demo between semesters shows blank screens.
Every scripted beat needs believable courses and mixed assignment states to exist before anything can be shown. [E1] [E3]

**User story**
As the presenter, I need the app pre-loaded with a realistic semester so that every demo beat has data to show without live network access.

**In scope**
- Repeatable known-state dataset: courses, mixed assignment states, category weights, syllabi
- Restorable on demand to the exact same state

**Out of scope**
- Live syncing (ticket 4.1)
- How the data is stored or loaded

**Acceptance criteria** *(revisable against the user story; flag conflicts, don't build to a wrong criterion)*
- [ ] A fresh start with the fixture shows at least 4 courses with overdue, due-soon, submitted, and graded items
- [ ] The grade-projection and document-answer beats return correct answers from fixture data alone
- [ ] Restoring the fixture twice yields identical visible state

**Depends on:** none
**Serves:** demo beats 1-3
**Delta:** build (nothing like this exists in the repo per the map)
**References:** [E1] repo-state map: no seed/fixture found · [E3] platform docs, accessed 2026-07-13, observed fact it supports

*Before building: validate the AC against current reality; conflicts go back to the ticket, don't build to a wrong criterion.*

---

Why this is the bar:

- Context says why now and cites evidence; the story carries the durable intent.
- Scope bullets are the creep guard; the out-of-scope names where deferred work lives.
- Every AC is observable by a person using the product; none names a technology or approach.
- Delta is judged against the repo-state map, and Serves ties the ticket to a launch-bar beat.
