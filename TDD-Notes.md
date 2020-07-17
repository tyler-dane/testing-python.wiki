# Step-by-step
- Write failing test
* define function in test, not beforehand in prod code

- Update function/method just enough to make test pass (don't optimize right away)

- Write new failing test
- Improve func/method (or create new one)

- Refactor: make the code better
- Re-run previous tests to make sure the refactor didn't break anything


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
- Ensure individual pieces work together

## End-to-End
- Ensure entire app works from user's perspective


# Resources
https://www.linkedin.com/learning/javascript-test-driven-development-es6