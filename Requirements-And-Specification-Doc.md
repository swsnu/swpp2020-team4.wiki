# QuantCash requirements and specification document

2020-10-16 version 1.0

2020-10-31 version 1.1

2020-11-03 version 1.1.1

2020-12-12 version 1.1.2

## Project Abstract 1

⇒ Quant Cash is an ecosystem for quant algorithm developers and consumers to develop, test, and share quant algorithms. It provides an integrated development and test environment for quant algorithm developers. It provides users with datasets, automated backtesting (testing algorithm against past stock data), testing algorithm's performance against every day's stock market data. Developed algorithms can be shared to other users, so that they can develop even better algorithms on top of it. Datasets that can be used by algorithms can be added by users, and it can also be shared to other developers.

## Document Revision History

- Rev. 1.1.2. 2020-12-12 - More change in user stories
- Rev. 1.1.1. 2020-11-03 - Some more change in user stories
- Rev. 1.1.0. 2020-10-31 - Change in UI design, and corresponding user stories.
- Rev. 1.0.0. 2020-10-16 
- Initial version

## Customers

The target customers of QuantCash are quant algorithm developers who develop quant algorithms from their ideas, but lack developing tools, testing tools, and datasets. These developers will use datasets and coding template of Quant Cash to develop algorithms, and evaluate it by backtesting and daily testing with the automatic testing tools of of Quant Cash.

## Competitive Landscape
![comp landscape](https://user-images.githubusercontent.com/54811538/96330737-9d952900-1092-11eb-88c9-9a310e5e2526.png)   
Most similar services only provide limited development tools, and user friendlyness is rarely found. Support for external datasets is rarely found feature that supports universality and openness of algorithm developments. Especially, support for optimization using Bayesian optimization is a unique but very helpful feature, increasing profit rate with less effort.

## User Stories

### Landing Page

Page Overview

```
**Landing Page contains
		a. Upper menu bar which contains Leaderboard button
                b. Login button and Signup button.
		c. Several sections, including but not limited to the following
			- Service introduction
			- Today's selected algorithm**
```

Story1

**Feature**:  Menu

**Actors**: User

**Sprint**: 2nd

**Precondition**: Nothing

**Scenario**:

```
1. There are login button, sign up button, and leaderboard button on langding page.
2. When user clicks login button
	 Then login pop-up opens
3. When user clicks sign up button
	 Then sign up pop-up opens
4. When user clicks leaderboard button in upper bar,
	 Then leaderboard page opens
```

**Exception**: Nothing

**Acceptance test**:

```
Feature: Redirects to other pages

Scenario 1:
Given user is on landing page
User presses login button
Then user should see the login pop-up

Scenario 2:
User presses sign up button
Then user should see the sign up pop-up

Scenario 3:
User presses leaderboard button
Then user should be on leaderboard page
```

### **Login Pop-up**

Story1

**Feature**: Login

**Actors**: User

**Sprint**: 2nd

**Precondition**: User signed up so is a member of QuantCash

**Scenario**:

```
1. There is a login button on the landing page.
2. When user clicks a login button,
3. Then a login pop-up opens which contains
	‘username input’,
	‘password input’,
	and ‘confirm button’,
4. When the user enters his username and password and clicks confirm button,
5. Then the user should be logged in.
```

**Exception**:

```
When username and password is not valid, then open an alert window.
```

**Acceptance test**:

```
Scenario1:
Given user is on landing page
When user presses log in button
Then user should see the log in pop-up
And there are
username input box,
password input box,
and confirm button
When user enters his own username and password
And click confirm button
Then user should be logged in 
```

### Sign up Pop-up

Story1

**Feature**: Sign up

**Actors**: Users

**Sprint**: 2nd

**Precondition**: Nothing

**Scenario**:

```
1. There is a sign up button on the landing page
2. When the user clicks a sign up button
3. Then a sign up pop-up opens which contains
        ‘name input’
        ‘email input’
        ‘password input’
        ‘confirm button’
4. When the user enters his name, email and password and click confirm button
5. Then the user should be a member of QuantCash and should be redirected to the landing page.
```

**Exceptions**:

```
(1) When any of input areas are empty, open alert window.
(2) When entered email exists already, open alert window.
```

**Acceptance test**:

```
Given user is on landing page
When user presses sign up button
Then user should see the sign up pop-up
And there are
name input box
email input box
password input box
confirm button
When user enters his name, email and password
And clicks confirm button
Then user should be a member of Quantcash and should be redirected to the landing page.
```

### Dashboard Page

Page Overview

```
**Dashboard Page contains 
       a. Upper Nav-bar that is consistent throughout whole logged-in section
       b. Several sections, including but not limited to the following
       - List of backtest progress/result of submitted algorithms
       - List of current performance of submitted algorithms (TBD)
       - TBD**
```

Story1

**Feature:** User checks submited algorithm's backtest progress/result

**Actors:** User

**Sprint:** 2nd

**Precondition:** User successfully submited an algorithm before, automatically starting to backtest it.

**Scenario:**

```
1. User logins.
2. User clicks Dashboard Button to move to dashboard page.
3. User sees a list of submitted algorithms from the side-bar of dashboard page.
4. User can select one item from the list in the side-bar by clicking it.
5. User then can see the current progress of algorithm's backtest in backtest tab (ETA)
6. User can see test result if selected algorithm has successfully completed backtest.
7. Test result includes profit rate and Maximum Drop Down of the algorithm.
```

**Exceptions:**

```
(1) If the user is not logged in, button to dashboard page will not be shown
(2) If not logged in user opens dashboard page, user be redirected to landing page.
(3) If selected algorithm's backtest failed, the error message will be shown instead.
```

**Acceptance Test:**

```
When user clicks Dashboard button, user will be redirected to dashboard page.
In the side-bar, user will see complete list of submitted algorithms.
The list should show algorithms' name, submitted time, and result/progress of test.
By clicking any item on the list, user can see more detailed information.
If the algorithm's backtesting succeeded, MDD and profit rate should be shown in the backtest tab.
If the algorithm's backtesting failed, error message should be shown in the backtest tab.
```

Story 2

**Feature:** User checks submitted algorithm's simulation result

**Actors:** User

**Sprint:** 3rd

**Precondition:** User successfully submitted an algorithm before, and the backtest has succeeded.

**Scenario:**

```
1. User logins.
2. User clicks Dashboard Button to move to dashboard page.
3. User sees a list of submitted algorithms from the side-bar of dashboard page.
4. User can select one item from the list in the side-bar by clicking it.
5. User then can see the current progress of algorithm's simulation in simulation tab.
6. User can see the accumulated result of daily simulation if selected algorithm has successfully completed backtest.
7. Simulation result includes daily profit rate.
```

**Exceptions:**

```
(1) If the user is not logged in, button to dashboard page will not be shown
(2) If not logged in user opens dashboard page, user be redirected to landing page.
(3) If selected algorithm's backtest failed, the error message will be shown instead.
```

**Acceptance Test:**

```
When user clicks Dashboard button, user will be redirected to dashboard page.
In the side-bar, user will see complete list of submitted algorithms.
The list should show algorithms' name, submitted time, and result/progress of test.
By clicking any item on the list, user can see more detailed information.
If the algorithm's backtesting succeeded, the accumulated simulation result from the submission date to yesterday should be shown in the simulation tab.
If the algorithm's backtesting failed, error message should be shown in the simulation tab.
```

### Code-Writing Page

Page Overview

```
**Code-Writing Page contains 
       a. Upper Nav-bar that is consistent throughout whole logged-in section
       b. 4 Code Snippet tab in which algorithm codes that corresponds to each element of complete
          quant-algorithm will be written. 
       c. four tabs to write code snippets, one for each snippet. Each tab contains
                - "import-button" to import the ready-made code snippets
                - code snippet area, which the names are: "Select-Candidate-Stocks", 
                  "Decide-What-To-Buy" "Decide-What-To-Sell", "Decide-trade-amount"
                - "validate-button" at the bottom of the tab that validates the written code is 
                  appropriate to be registered in the quant-cash server
                - "submit-button" at the bottom of the tab that allows user to submit the snippet
                  to the quant-cash server so that it can later be used for full algorithm construction
       d. "valid-sign" at the bottom that visually notifies all 4 snippets have passed validation,
          thus qualifying as a complete working quant algorithm.
       e. "submit-button" at the bottom of algorithm-snippet area that allows user to submit the algorithm
          to the quant-cash server
       f. "save-button" at the left of the page that allows user to save the codes they have written to
          the browser so that when they come back later they can continue.
       g. "back-button" at the left of the page that allows user to cancel the written code.
       h. "validate-button" for the algorithm that allows user to go through 1) syntax-check, 2) short
          sample-backtest before finally submitting the algorithm.
       i. For the whole algorithm and for each algorithm-snippet area, title and description input
          area is provided.** 
```

**Story 1.** 

**Feature**: Write algorithm-snippet codes

**Actors:** Customer (quant engineer)

**Sprint:** 2nd

**Scenario:** 

```
1. When user enters 'code-writing page', then user can see the following components regarding snippet tab 'select-candidate-stocks':
    a. "input-field" for the code
         - Annotation explaining QuantCash namespace variables provided in the scope of given snippet are provided at the top of the input field
         - Annotation explaining the input and output of each namespace variables are provided at the top of the input field.
    b. "validate-button" below to the snippet "input-field" to test the single snippet.
    c. "submit-button" below to the snippet "input-field" to submit the snippet.
2. When user starts writing code in the snippet "input-field" with python, then the "save-button" is activated.
3. When user starts writing code in the snippet "input-field" with python, then the "validate-button" of the snippet is activated.
4. When user starts writing code in the snippet "input-field" with python, then written codes are displayed in the code-input field.
5. When user clicks on the "validate-button" of the snippet, then the validation test begins.
6. When the validation of the snippet has succeeded, the "submit-button" of the snippet is activated.
7. When all four snippets is validated, the "submit-button" of the algorithm is activated.
```

**Preconditions:** 

```
(1) User has signed up before and logged in
(2) User has selected 'None' option for snippet import on bottom-left corner
(3) User has turned off 'Optimize' option next to 'Select-candidate-stock'
```

**Exceptional Case:** 

```
WHEN pre-given return variable is deleted
THEN 'validate-button' is deactivated
AND red warning message saying 'the input does not return valid variable' is displayed
below the code input area.
```

**Acceptance Tests:**

```
Feature: Write algorithm-snippet codes
As a quant engineer, I want to write code for any one of algorithm snippet that adds up to a quant algorithm
Background:
    Given the customer has logged in
    And is on 'code-writing' page
    And has turned off optimize toggle in case of writing codes for 'select-candidate-stock' snippet
    And has selected 'None' option for snippet import dropdown
    And return variable pre-given is not deleted
Scenario: 
		When the customer clicks and input python codes in any one of 4 algorithm-snippet area
		Then the input code should appear in the code input area
		And 'save-button' is activated
		And 'validate-button' is activated
Scenario:
		When the customer delete previously written input so that the length of input is zero
		Then the 'save-button' is deactivated
    And 'validate-button' is deactivated
```

**Story 2.** 

**Feature**: Save algorithm codes

**Actors:** Customer (quant engineer)

**Sprint:** 2nd

**Scenario:** 

```
i. When user presses save-button,
	 Then the input code written so far is saved in the browser
ii.When the code is saved, 
	 Then 'save-button' is disabled until new input is added
iii.When the code is saved,
   Then a green message 'successfully saved' appears at the bottom of the code-input area.
iv. When user presses 'resume-button' from 'saved-algo' tab on 'Manage' page,
   Then user is redirected to 'code-writing' page,
   Then code-input area for corresponding algorithm-snippet is filled with the saved user code.

```

**Preconditions:** 

```
(1) User has previously written code into code-input area for corresponding algorithm-snippet
```

**Exceptional Case:**

```
WHEN user saves the input code in incognito mode
THEN page cannot load the saved input after user reopens and navigate to the page. 

WHEN user manually types "localStorage.clear()" in the browser console after saving
THEN page cannot load the saved input after user reopens and navigate to the page.
```

**Acceptance Tests:**

```
Feature: Save algorithm-snippet codes
		As a quant engineer who've put in effort writing codes in 'code-writing' page,
    I want to save codes that I've written in the code-input area so that I can continue on
from where I left off later.

Background:
		Given the customer has logged in
    And is on 'code-writing' page
    And has previously written some codes into the code-input area

Scenario 1: 
		When the customer types "print('Hello world')" in the code-input area and hits save-button 
below the algorithm-snippet area
		Then the save button should turn green and deactivated

Scenario 2:
		When the customer leaves the page or turn off the browser window after performing above action
and navigate back to 'code-writing' page
		Then code line "print('Hello world')" is present in corresponding code-input area of the algorithm-snippet area.
		And the save-button is green and deactivated

Scenario 3:
		When the customer performs the first scenario and type some additional code "print('Welcome back')"
		Then the save-button turns grey and activated
```

**Story 3.** 

**Feature**: Cancel writing algorithm

**Actors:** Customer (quant engineer)

**Sprint:** 2nd

**Scenario:** 

```
(case 1)
i. Given that user code is saved and save-button is green & deactivated
	 When user presses cancel-button,
	 Then the user should be directed back to 'Manage' page

(case 2)
i.Given that user code is not saved and save-button is grey & unactivated, 
	 Then confirm window should pop up, with message "The changes will be lost. Will you continue?"
ii. When user confirms the popup
		 Then user will be directed back to 'Manage' page
iii. When user cancels the popup
		Then user will stay on the 'code-writing' page and all the changes will be remained unchanged
```

**Preconditions:**

```
case 1: User has made changes to codes since last save
case 2: User has not made changes to codes since last save
```

**Exceptional Case:**

```
WHEN the user manually clicks close button of browser or back button
THEN the changes will be lost without warning message
```

**Acceptance Tests:**

```
Feature: Cancel writing algorithm-snippet codes
		As a quant engineer who've decided to cancel the work I've been working on,
    I want to cancel writing the algorithm.

Background:
		Given the customer has logged in
    And is on 'code-writing' page
    (case 1)
    And has previously written some codes into the code-input area since last save
		(case 2)
    And has saved or not written any codes yet

Scenario (case1): 
		When the customer hits 'cancel-button'
		Then confirm pop-up shows up with message "The changes will be lost. Will you continue?"
		Given that user confirms, all changes since last save will be lost and user will be 
		redirected to 'Manage' page.
		Given that user cancels, user stays on the 'code-writing' page and no changes will be
		lost.		

Scenario (case2):
		When the customer hits 'cancel-button'
		Then the customer will be redirected to 'Manage' page without any warning
```

**Story 4.** 

**Feature:** Validate the 'Select-Candidate' algorithm snippet 

**Actors:** Customer (quant engineer)

**Sprint:** 2nd

**Scenario:** 

```
i. Customer hits 'validate-button' after writing codes for 'select-candidate' algorithm-snippet
ii. Loading gif shows up until validation process at the backend finishes
iii. (case 1) Given that the code passes validation, text that says "Validation Success"
shows up under the code-input area.
     (case 2) Given that the code fails validation, text that says "Validation Failure"
shows up under the code-input area with error log.
```

**Preconditions:** 

```
User has written codes to algorithm-snippet that returns pre-given return value
```

**Exceptional Case:**

```
If server doesn't respond within a minute, then pop-up alert that says "Cannot validate for now. 
please try again later".  
```

**Acceptance Tests:**

```
Feature: Validate the 'Select-Candidate' algorithm snippet 
		As a quant engineer who's ready to submit the written code snippet for 'select-candidate',,
    I want to validate the code to check for syntax/runtime errors.

Background:
		Given the customer has logged in
    And is on 'code-writing' page
    (case 1)
    And has previously written some codes into the code-input area for 'select-candidate' that doesn't 
    provoke an error
		(case 2)
    And has previously written some codes into the code-input area for 'select-candidate' that 
    provoke errors.

Scenario (case1): 
		Given that the user code consists of correct output type (Pandas Dataframe) of data
pointed at the pre-given return variable, no undefined variable other than those included in 
QuantCash namespace variables that matches scope of "select-candidate' (such as "universe"), and 
no other source of errors such as syntax error, value error, type error and so on
		When the customer hits 'validate-button'
		Then Loading gif shows up until the validation procedure ends
		Then a message saying "Validation Success" shows up under the code-input area.
		And 'submit-button' will be activated

Scenario (case2):
		Given that the user code contains source or error including but not limited to syntax
error, value error and type error
		When the customer hits 'validate-button' 
		Then Loading gif shows up until the validation procedure ends
		Then a message saying "Validation Failure" shows up under the code-input area
		And 'submit-button' stays deactivated
```

**Story 5.**

**Feature:** Import the algorithm snippet

**Actors:** Customer (quant engineer)

**Sprint:** 4th

**Scenario:** 

```
i. Customer hits 'import-button' and import modal appears
ii. When the user selects one of snippet and press 'import-icon-button',
Then name, description and code of the snippet fills in corresponding type of snippet writing section.
```

**Preconditions:** 

```
User has entered 'code-writing' page
```

**Acceptance Tests:**

```
Feature: Import the algorithm snippet
	As a quant engineer who wants to import the algorithm snippet,
	I want to import the algorithm snippet that I liked or I made

Background:
		Given the customer has logged in
    And is on 'code-writing' page

Scenario:
		When user hits the import button 
		Then a modal containing list of snippets user liked or made appears
                Then user hits the import icon button
                Then name, description and code of the snippet fills in corresponding type of snippet writing section
```

**Story 6.**

**Feature:** Submit the algorithm snippet

**Actors:** Customer (quant engineer)

**Sprint:** 2nd

**Scenario:** 

```
i. Customer hits 'submit-button' after validation succeeded
ii. When the submission completes, message saying "Submission Success" shows up under the 
submit-button. 
```


**Preconditions:** 

```
User has completed validation and submit-button is activated
```

**Exceptional Case:**

```
If server doesn't respond or responds with invalid http code
Then pop-up alert that says "Cannot submit for now. 
please try again later" appears.

If any one of algorithm snippet size exceeds 65,535 characters (max size for mysql text)
Then pop-up alert that says "Too much codes: Cannot submit" appears.
```

**Acceptance Tests:**

```
Feature: Submit the algorithm snippet
	As a quant engineer who's finished validation for the algorithm-snippet code I've written,
	I want to submit the code so that I can use it for complete algorithm implementation later.

Background:
		Given the customer has logged in
    And is on 'code-writing' page
    And has previously completed code validation successfully

Scenario:
		When user hits the submit button 
		Then message saying "Submission Success" shows up under the submit-button after successful upload to the server.
```


Future Stories

- Story: User wants to check the performance of submitted algorithms.

    Feature: Compute and show transaction log and profit rate of user's algorithm by date

    Sprint: 3

- Story: User wants to search for code snippets

    Feature: Let users to search code snippets by name, and import it to their code.

    Sprint: 3

- Story: User will get their algorithms optimized

    Feature: Backend server will automatically optimize user's written algorithm using Bayesian optimization

    Sprint: 5


---

### UI details
![UI ](https://user-images.githubusercontent.com/54811538/96330973-63c52200-1094-11eb-9f77-91a45543bbe4.jpg)
---
