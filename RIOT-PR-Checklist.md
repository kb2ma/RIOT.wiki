Ensure the PR passes these tests:

``make buildtest`` -- Builds for all boards. Run in example directory. Not sure if changes must be committed before running.

Run the rest of the tests from the top level directory:

``BRANCH="gcoap/observe" ./dist/tools/whitespacecheck/check.sh`` -- Must have committed changes. Scan output for affected files.
