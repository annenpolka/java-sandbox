---
name: verify
description: Run all JUnit 5 tests and report results. Use after making code changes to verify correctness.
---

Run the test suite and report results:

1. Run `mise run test` to execute all JUnit 5 tests
2. If tests fail, analyze the failure output and report:
   - Which tests failed
   - The assertion error or exception
   - A brief suggestion for the fix
3. If all tests pass, confirm with a short summary (e.g., "3 tests passed")
