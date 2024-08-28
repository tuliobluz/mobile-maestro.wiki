# Family app test plan

App: This app makes it easier and more heartfelt to maintain the connection between seniors and their families. It allows you to check in with your seniors anytime and anywhere and find out how they are doing. Simple video calls and chats make family members feel closer to each other, even when they are physically apart. Photos and messages can be easily sent to the senior's family tablet, making it easy for grandchildren who live far away to stay in regular contact with their grandparents and share their daily experiences with them.

Features: messaging, calling, invitation, and check-in.

# Test plan

Scope: The app should be tested to achieve a good user experience, such as reliability, and integrity, to avoid as much as possible production issues. Assuming that the Tech Team decided to use the pyramid of test and shift-left concept to deliver faster, reliably, and quality, the test plan will describe how we can reach it.

## Type of testing:

* [Manual Tests](https://github.com/tuliobluz/mobile-maestro/wiki/Manual-tests) The stakeholders use the app, simulating end-user behavior to identify defects or issues. The key objective is to ensure that all features function as intended and that the software meets the specified requirements. With Manual testing, we want to detect usability issues, ensure a good user experience, and validate scenarios that are difficult to automate.
* [Automated Test](https://github.com/tuliobluz/mobile-maestro/wiki/Automated-Tests) is the implementation of an automation tool to execute test cases.
* **Manual Regression test** is performed to find out whether the updates or changes had caused new defects in the existing functions.

## Test cases:

Some test cases are covered by the UI or API Automation test, according to our confidence in our frameworks we should decide to perform the manual regression test. In case, we have a big refactor or an important version update we should perform the manual regression test for all scenarios.

In case, our confidence in our frameworks is low we should work on refactoring and improving them.

Confidence should be measured by issues found in Productions that were not caught by any automation and the number of flaky tests.

### Issue Board

Any issue or bug found should be reported to our [Issue Board](https://github.com/tuliobluz/mobile-maestro/issues).

When you open a new issue the bug template is already set up, making it easy to report any issue or bug.

**Notes:**
* According to the shift-left concept we need the QA Team involved in the early
process of new functionalities;
* Developers have to follow the good practice of development;
* To be merged in the main branch, the merge request should pass all stages in the
pipeline, be reviewed and approved after all the clarification;
* All members of the team are responsible for any issue in the application;
* For every blocker issue in production after the fix, it should be discussed in a
post-mortem how the issue was caught, the solution, and how it can be avoided. The
goal of post-mortem is not to blame someone, but to find a way to avoid it.