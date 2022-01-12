## Testing with Databases

_When there is any way to test without a database, test without the database!_

## Why Test with Databases?
Many applications include a database to persist objects or data into longer-term storage. The database is a necessary part of the application, so verifying that the database is used properly is a necessary part of building the application. The use of _Database Sandbox_ (650) to isolate developers and testers from production and each other is a fundamental practice on almost every project.

## Issues with Databases
Many issues relate to the fact that the fixture is persistent.

### Persistent Fixtures
Tests that interact with a database tend to run much more slowly than tests that can run entirely in memory.



Maybe... a good idea to check DBUnit?