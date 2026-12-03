# Skill: tdd

1. Agree with the user on the interface and which behaviors to test. Test through public interfaces, not implementation details.
2. Vertical loop, one behavior at a time: write ONE failing test (red) -> minimal code to pass (green) -> repeat. Never write all tests first.
3. Refactor only when green. Run only the targeted tests for the code you touched and say what they cover.
4. Prefer deep modules: small interface, substantial behavior.
