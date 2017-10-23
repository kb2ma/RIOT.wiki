Ensure the PR passes these tests:

``make buildtest`` -- Builds for all boards. Run in example directory. Not sure if changes must be committed before running.

``CI_BASE_BRANCH=master make static-test`` -- Various tests. Run in top level directory. Changes must be committed to feature branch before running.

WARNING: If your work is based on unmerged commits (like from another PR) and your master branch includes more recent commits, _static-test_ will _**rebase from master**_ and those unmerged commits will be overwritten.