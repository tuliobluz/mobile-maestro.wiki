# UI Automation
As UI Automation is slower and more expensive, we should focus on the main functionalities of the app. In case it is not possible we need to find a way to be tested in previous layers(Unit test and Integration test).

Tool: [Maestro Mobile](https://maestro.mobile.dev/) Maestro is the simplest and most effective mobile UI testing framework.

## Device to test
The end-to-end UI will be running following the below configuration according to the business team those are the most used configurations:
(I am pretending that those are the most used devices by the users of the app and it was decided by the business team)

- Medium Tablet - Android API 35
- Apple iPad 10.2 - iPadOS is 17.6.1

## Set up

- You can find all the instructions on how to set up on [Installing maestro](https://maestro.mobile.dev/getting-started/installing-maestro)

## Our framework structure

- We will structure the framework according to [Maestro Best Practices Structuring](https://blog.mobile.dev/maestro-best-practices-structuring-your-test-suite-54ec390c5c82) 

## When and where UI automation runs

* The developer/qa will be able to set up at local computer to run and be able to debug any issue.
* Ideally when all the CI set up is done the UI Automation should run for every branch version environment.
  * You can follow up on how to set up the [Maestro on CI](https://cloud.mobile.dev/getting-started/integrate-into-ci)

# API Automation
Automated testing that focuses on the performance and functionality of APIs

Tool: [Postman](https://www.postman.com/api-platform/api-test-automation/) Postman is an [API platform](https://www.postman.com/api-platform/) for building and using APIs. Postman simplifies each step of the API lifecycle and streamlines collaboration so you can create better APIs—faster.

## When and where API automation runs

* The developer/qa will be able to set up at local computer to run and be able to debug any issue.
* Ideally when all the CI set up is done the API Automation should run for every branch version environment.
  * You can follow up on how to set up the [Postman on CI](https://learning.postman.com/docs/integrations/ci-integrations/)

# Test cases covered by Automated test

You can find all the test cases on the page [Test cases](https://github.com/tuliobluz/mobile-maestro/wiki/Test-cases), there you will be able to see which scenarios are covered by UI Automation or API Automation


