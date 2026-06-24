This page details the best practices of the GRNsight Team's DevOps Workflow.

## Issue Tracking
### Creating a New Issue
- Each team member should create new issues as they arise.  When reporting an issue, please follow the following best practices:
  - Give the issue a descriptive title that specifically defines what the bug or issue is about.
  - Add as much detail to the description as you can.
  - When reporting a bug, first make sure that the bug is reproducible by you.
      - Report the version of the GRNsight software in which you saw the bug and which browser you were using.
      - List the specific series of actions that you took that caused the buggy behavior.
      - Include any files that you used.
      - Include screenshots, if they are helpful to show the behavior or show specific error messages.
  - Make sure that you label each issue with the appropriate tags.
      - Each issue should have at least two tags:
        - A priority tag:
          - `priority 0` is the top priority and means that the issue is actively being worked on.  If it is a new issue, this tag means that the issue is urgent (like the GRNsight server crashed or major bug).
          - `priority 0.5` is next in line.  This tag is used to indicate the next tasks after the `priority 0` issues have been addressed.
          - `priority 1` is next in line.  This is used for lower-priority issues and feature requests.
          - `priority 2` is next in line.  This is used for items to be addressed in the future, time-permitting.
          - `ongoing` is used for _evergreen_ issues that are kept open to maintain comment threads and notifications.  For example, Issue #406 is used to notify the team that beta has been refreshed.
        - One or more functional tags to denote which area of the project the issue refers to.  Commonly used tags are:
          - `bug` for problems
          - `feature request` or `enhancement` to request new features.
          - `documentation` refers to the Documentation on the website or on this wiki
          - `testing` is used when the task is to test something or write tests

This is a work in progress.  Some useful sources for software carpentry:
- [Episode 0323: The Non-Accidental Programmer](https://github.com/lmu-cmsi1998-spring2026/assignments/blob/main/the-non-accidental-programmer.md)
- [Episode 0427: Welcome to the Multiverse](https://github.com/lmu-cmsi1998-spring2026/assignments/blob/main/welcome-to-the-multiverse.md)
- [Learn Git Branching](https://learngitbranching.js.org/)