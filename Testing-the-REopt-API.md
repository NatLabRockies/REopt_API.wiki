The REopt API has a built-in testing framework, where each Django app has a `test` directory that is run automatically via the Django manage.py function. _All examples provided here assume that you are in the directory that you cloned the REopt API into (the same directory as manage.py) and that you have the python virtual environment activated_.

Note that the test framework does not rely on the Celery nor Redis servers. Tasks are run in "eager" mode when testing and are not managed. Also, tests do not affect your "reopt" Postgres database - the test framework creates a test database for the tests and then deletes after the tests complete.

To run the full test suite:
```
python manage.py test
```
To see more output from the test suite (eg. which test is currently running:
```
python manage.py test -v 2
```
A good option to know is `--failfast`, as in:
```
python manage.py test --failfast
```
which will stop the test suite as soon as one test fails or errors.

You can also test individual apps:
```
python manage.py test reo.tests
```
Or an individual test function:
```
python manage.py test reo.tests.test_wind
```
All they way down to a single test within an app's test suite:
```
python manage.py test reo.tests.test_reopt_url.EntryResourceTest.test_complex_incentive
```
