In between major releases of the GRNsight Master, there are smaller releases of the beta branch, which is updated once the programmer submits a pull request to have their work pushed to beta after certain checkpoints are reached or goals are accomplished. The following outlines the process for preparing to release a new version of beta:
* Individually, submit a pull request and check that everything on your branch works correctly (to avoid creating bugs in beta that did not previously exist)
* Professor Dondi or Professor Dahlquist will review all pull requests intended for Beta and make sure they are approved
* Merge the pull requests into `beta`, resolving any conflicts
* Test `beta` locally and make hotfixes as needed
* Push `beta` to GitHub
* `ssh beta@grnsight.cs.lmu.edu` and `git pull` on the beta clone on that host
* Test http://dondi.github.io/GRNsight/beta
* Edit `gh-pages` indicating new version number and revision date
