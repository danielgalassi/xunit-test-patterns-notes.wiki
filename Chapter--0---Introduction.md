## The Fragile Test Problem

### Behavior Sensitivity

If the behaviour of the system is changed, any tests that validate the modified functionality will most likely fail when replayed.

### Data Sensitivity

All tests assume some starting point, called the **test fixture**; this **test context** is sometimes called the "pre-conditions" or "before picture" of the test.

## Patterns versus Principles versus Smells

The book describes three kinds of patterns. The most traditional kind of pattern is the "recurring solution to a common problem". There are three levels of patterns:
* Strategy-level patterns have far-reaching consequences.
* Test Design-level patterns are used when developing tests for specific functionality.
* Test coding idioms describe different ways to code a specific test.

The book includes patterns the author does not necessarily advocate. It describes the advantages and disadvantages of each of those patterns, allowing readers to make informed decisions about their use.
