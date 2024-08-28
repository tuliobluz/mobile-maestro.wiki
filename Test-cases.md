## Test cases

**The priority:** determines the importance of the feature.

**Covered by:** UI Automation, API Automation

**Global Pre-condition:** The user should already be invited to the family app by the senior app.

### Messaging 

**Priority: Medium**
| ID  | Title | Pre-conditions  | Steps  | Expected result  | Covered by |
|---|---|---|---|---|---|
|  TC_01 |  User sends text message | N/A |  1. the user opens the messages <br> 2. Input a text and Send the message <br> | The user should see the text message and message status on the chat <br> The app should send the request to the Senior App | UI Automation |
|  TC_02 |  User sends audio message | the user allows Microphone usage by the app |  1. the user opens the messages  <br> 2. Input audio and Send the audio <br> | The user should see the audio message and message status on the chat <br> The app should send the request to the Senior App <br> The user should be able to reproduce the audio message| |
|  TC_03 |  User call via message page | The user allows Microphone and Video usage by the app |  1. The user opens the messages  <br> 2. The user calls the senior <br> | The user should have a call ongoing <br> The app sends the request to the Senior App | UI Automation | 

### Calling 

**Priority: High**
| ID  | Title | Pre-conditions  | Steps  | Expected result  | Covered by |
|---|---|---|---|---|---|
|  TC_04 | User call via home page | The user allows Microphone and Video usage by the app |  1. The user calls the senior | 1. The user should have a call ongoing <br> 2. The app sends the request to the Senior App | UI Automation | 

### Invitation 

**Priority: Medium**
| ID  | Title | Pre-conditions  | Steps  | Expected result  | Covered by |
|---|---|---|---|---|---|
|  TC_05 | The user invite a new family member| N/A | 1. The user goes to the settings <br> 2. The user opens families <br> 3. The user opens families group <br> 4. The user opens an invitation to family member <br> 5. The user inputs a valid email and submits it |  1. The user should see the successful message <br> 2. The app sends the request to the email services with the invitation to be processed <br> 3. The user should see the new member on the list| UI Automation |

### Checkin

**Priority: High**

Checkin Data

**No as an answer from the senior app**
| ID| Type | Scenario | Following up | Covered by |
|---|---|---|---|---|
| TC_06_01| How are you? | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | UI Automation |
| TC_06_02| Do you need something? | Sends a request to the senior app |  1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |
| TC_06_03 | Should I come to visit you? | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |
| TC_06_04 | Did you drink enough? | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |
| TC_06_05 | Have you taken your medication? | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |
| TC_06_06 | Don't forget your appointment today! | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |

**Different answer that No**
| ID| Type | Scenario | Following up | Covered by |
|---|---|---|---|---|
| TC_06_07| How are you? | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | UI Automation |
| TC_06_08|  Do you need something? | Sends a request to the senior app |  1. Reply with: Urgent? <br> 2. Complete & Start call <br> 3. Complete & Send Message  | API Automation |
| TC_06_09|  Should I come to visit you? | Sends a request to the senior app | 1. Ok, I'm coming **Day**. <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |
| TC_06_10|  Did you drink enough? | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |
| TC_06_11| Have you taken your medication? | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |
| TC_06_12| Don't forget your appointment today! | Sends a request to the senior app | 1. Complete check-in <br> 2. Complete & Start call <br> 3. Complete & Send Message | API Automation |

| ID  | Title | Pre-conditions  | Steps  | Expected result  | Covered by |
|---|---|---|---|---|---|
|  TC_06 | The user checks in the senior |  N/A | Send Checkin from Checkin Data table - Type |  The user should be addressed to the scenario for the checkin. | N/A |
|  TC_07 | The user cancel check-in | The should had send a check-in | 1. Open check-in <br> 2. User cancel check-in  | The user should see the check-in list from the Checkin Data table | API Automation |
|  TC_08 | The user checkin history| The should had send at least one check-in | 1. Open check-in <br> 2. The user opens Previous check-ins  | The user should be able to see the check-in history | API Automation |