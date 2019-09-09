### Overview

To support integration testing the unit tests in this python package include a parallel set of tests reside in the existing test framework and can be activated if **NDEX2_TEST_SERVER** environment variable is set (the other two environments are just assumed to be set) before invoking `make test`:

* **NDEX2_TEST_SERVER** -- The host to use for the integration tests

* **NDEX2_TEST_USER** -- The username to use for the integration tests. This account should already exist

* **NDEX2_TEST_PASS** -- The password for the user

The unit tests assume no existing data on the server and add needed networks/networksets to perform the various tests.

### Example invocation

Below assumes you are in the base directory of source tree

```bash
export NDEX2_TEST_SERVER="public.ndexbio.org"
export NDEX2_TEST_USER="bobsmith"
export NDEX2_TEST_PASS="warnerbrandis"
make test
```


