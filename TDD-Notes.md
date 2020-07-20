# Step-by-step
**Red --> Green --> Refactor**

Write failing test
* define function in test, not beforehand in prod code

Update function/method just enough to make test pass (don't optimize right away)

Write new failing test

Improve func/method (or create new one)

Refactor: make the code better

Re-run previous tests to make sure the refactor didn't break anything


# Effective Tests
## R.I.T.E.
### Readable
- More readable than code they cover
- **actual** behavior, **expected** behavior, **why**
### Isolated
- Code in one test can't affect others tests (setup & teardown)
### Thorough
- Tests edge cases and wide variety of situations
### Explicit
- Nothing hidden

## Unit Tests
- Test very specific, low-level functionality
- Cover a representative range of inputs
- If you can break your production code without breaking your tests, the tests aren't thorough enough


## Integration Tests
Ensure individual pieces work together

### Analogies
Pipe analogy
- unit tests ensure that each individual pipe works (doesn't leak, rust, etc)
- integration tests ensure network of pipes fits together and doesn't break the system

App analogy
- unit tests ensure front end works
- other unit tests ensure back end works
- integration tests ensure entire app works -- that nothing breaks when sending data from front-backend

### Two Categories of Integration Tests
1. Single-service 
- Test a single piece, or "service," of app end-to-end, independent of other pieces (database, server, frontend)
- Susceptible to outside change

2. Boundary
- Test the communication between app pieces (database <--> server <--> frontend)
- Don't use test doubles for these
- Slower to execute (but fewer of them)

### Test Doubles
Fake versions of operations/services
- operate quickly


Don't use test doubles as a band-aid for bad code. 

Most frequent misuse of test doubles:
- avoiding setup
- "Don't mock what you don't own" -- doesn't usually make sense to mock 3rd party API
- Never use test doubles in unit tests. Instead, make them less tightly-coupled

Types: Mocks, stubs

### Libraries

Sinon.js - test doubles (mocks, stubs, etc)

Supertest - node servers (integration tests without starting up node server)

----
## End-to-End
- Ensure entire app works from user's perspective


# Resources
https://www.linkedin.com/learning/javascript-test-driven-development-es6