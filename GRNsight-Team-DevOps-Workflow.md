This page details the best practices of the GRNsight Team's DevOps Workflow.

## Work Hours
- Generally students are enrolled for 1 unit of independent study research on a credit/no credit basis.  To enroll as a CMSI course, an independent study form needs to be filled out and submitted before the add deadline on the Friday of the first week of class.  To enroll as a BIOL course, Dr. Dahlquist will give permission to add the appropriate biology course.
- 1 unit of independent study research credit is a time committment of 4-5 hours per week.
  - 1 hour is devoted to the GRNsight meeting.
  - 4 hours are devoted to work on the project.
  - The 4-hour block should be consistent at the same day/time from week to week, and the expectation is that you complete those 4 hours each week. In other words, think of it like a job or class obligation that you always go to, regardless of your other workload that week.
  - Each student will fill out a time-card, which is a spreadsheet on Box shared between Dr. Dahlquist, Dr. Dionisio, and the student. This mimics what is actually done by consultants in industry.
- During each work session, you need to log an artifact.
  - If you have completed work that is ready to be merged into beta, submit a Pull Request.
  - If work is still in progress, post a comment to the issue detailing the work that you did and what is still left to do.
  - These PRs and comments need to be submitted before the meeting so that they can be reviewed beforehand and the meeting time can be used efficiently to address things that need to be discussed.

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
          - `website` is used for changes to the website on the `gh-pages` branch

## Pull Requests
- Before issuing a pull request, make sure that you have pulled from the `beta` branch, have resolved any conflicts, and tested your code to make sure it is still working.
- Use the issue # as part of the Pull Request name so that it will get tied to the appropriate issue.
- Give a short description of the fix.
- Paste the [Pull Request Checklist](https://github.com/dondi/GRNsight/wiki/Pull-Request-Checklist) into a comment in the Pull Request, and complete.
- Once that is complete, assign a reviewer (typically @dondi)
- Mark the issue status as `Code Review` in the Project
- Label the issue as `Code Review` on the issue

This is a work in progress.  Some useful sources for software carpentry:
- [Episode 0323: The Non-Accidental Programmer](https://github.com/lmu-cmsi1998-spring2026/assignments/blob/main/the-non-accidental-programmer.md)
- [Episode 0427: Welcome to the Multiverse](https://github.com/lmu-cmsi1998-spring2026/assignments/blob/main/welcome-to-the-multiverse.md)
- [Learn Git Branching](https://learngitbranching.js.org/)