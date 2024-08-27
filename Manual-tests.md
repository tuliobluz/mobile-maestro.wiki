# Test plan

Scope: The app should be tested to achieve a good user experience, such as reliability, and integrity, to avoid as much as possible production issues. Assuming that the Tech Team decided to use the pyramid of test and shift-left concept to deliver faster, reliably, and quality, the test plan will describe how we can reach it.

## Device to test
(I am pretending that those are the most used devices by the users of the app)

- Medium Tablet - Android API 35
- Apple iPad 10.2 - iPadOS is 17.6.1

Any issues that are not related to those devices should be addressed to our [Issues board](https://github.com/tuliobluz/mobile-maestro/issues) and the team has to decide if we will work on it.

## Manual testing

The stakeholders use the app, simulating end-user behavior to identify defects or issues. The key objective is to ensure that all features function as intended and that the software meets the specified requirements. With Manual testing, we want to detect usability issues, ensure a good user experience, and validate scenarios that are difficult to automate. 

The test cases below should be executed before any release to make sure all functionalities are working as expected.

All issues found should be addressed to our [Issues board](https://github.com/tuliobluz/mobile-maestro/issues) the stakeholder should take into consideration how the end user should be affected by the issue, and the priority of the feature.

## Test cases

**The priority:** How important the feature is

**Global Pre-condition:** The user should already be invited to the family app by the senior app.

### Messaging 

**Priority: Medium**
| ID  | Title | Pre-conditions  | Steps  | Expected result  |
|---|---|---|---|---|
|  TC_01 |  User sends text message | N/A |  1. the user opens the messages <br> 2. Input a text and Send the message <br> | The user should see the text message and message status on the chat <br> The app should send the request to the Senior App | 
|  TC_02 |  User sends audio message | the user allows Microphone usage by the app |  1. the user opens the messages  <br> 2. Input audio and Send the audio <br> | The user should see the audio message and message status on the chat <br> The app should send the request to the Senior App <br> The user should be able to reproduce the audio message <br> The app should send the call to the Senior App | 
|  TC_03 |  User call via message page | The user allows Microphone and Video usage by the app |  1. The user opens the messages  <br> 2. The user calls the senior <br> | The user should have a call ongoing <br> The app sends the request to the Senior App| 

### Calling 

**Priority: High**
| ID  | Title | Pre-conditions  | Steps  | Expected result  |
|---|---|---|---|---|
|  TC_04 |  | User call via home page | The user allows Microphone and Video usage by the app |  1. The user calls the senior | 1. The user should have a call ongoing <br> 2. The app sends the request to the Senior App| 

### Invitation 

**Priority: Low**
| ID  | Title | Pre-conditions  | Steps  | Expected result  |
|---|---|---|---|---|
|  TC_05 | |  N/A | 1. The user goes to the settings <br> 2. The user opens families <br> 3. The user opens families group <br> 4. The user opens an invitation to family member <br> 5. The user inputs a valid email and submits it |  1. The user should see the successful message <br> 2. The app sends the request to the email services with the invitation to be processed |

### Checkin

**Priority: High**

Checkin Data

**No as answer from the senior app**
| ID| Type | Scenario | Following up |
|---|---|---|---|
| TC_06_01| How are you? | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_02| Do you need something? | Sends a call to the senior app |  1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_03 | Should I come to visit you? | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_04 | Did you drink enough? | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_05 | Have you taken your medication? | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_06 | Don't forget your appointment today! | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |

**Different answer that No**
| ID| Type | Scenario | Following up |
|---|---|---|---|
| TC_06_07| How are you? | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_08|  Do you need something? | Sends a call to the senior app |  1. Reply with: Urgent? <br> 2. Complete & Start call <br> 3. Complete & Send Message  |
| TC_06_09|  Should I come to visit you? | Sends a call to the senior app | 1. Ok, I'm coming **Day**. <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_10|  Did you drink enough? | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_11| Have you taken your medication? | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |
| TC_06_12| Don't forget your appointment today! | Sends a call to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message |

| ID  | Title | Pre-conditions  | Steps  | Expected result  |
|---|---|---|---|---|
|  TC_06 | The user checks in the senior |  N/A | Send Checkin from Checkin Data table - Type |  The user should be addressed to the scenario for the checkin. |
|  TC_07 | The user cancel check-in | The should had send a check-in | 1. Open check-in <br> 2. User cancel check-in  | The user should see the check-in list from the Checkin Data table |
|  TC_08 | The user checkin history| The should had send at least one check-in | 1. Open check-in <br> 2. The user opens Previous check-ins  | The user should be able to see the check-in history | 