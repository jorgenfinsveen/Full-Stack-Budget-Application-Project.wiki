# 
---

## Table of contents

* Login and Registration
  * Login
  * Registration
    * Choosing a username
    * Password strength
* Navigating
* Dashboard
  * Barchart
  * Choosing the date
* Budget
  * Budget summary
  * Editing budget margin and dates
  * Adding transactions
  * Editing transactions
  * Deleting transactions
* Analytics
  * Linechart
  * Barchart
  * Filtering
* Logging out
* Questions?

---

## Login and Registration

In order to visit the Budget Application, you must either:

a) Run both back-end and front-end on localhost and visit [localhost:3000](http://localhost:3000/)
b) Consult the demonstration on [Budget Application Demo](http://haslerud.tech)

### Login
Upon visiting the application in your browser, you will be met by the following page:

<img width="521" alt="Skjermbilde 2023-04-26 kl  15 12 49" src="https://user-images.githubusercontent.com/44703456/234589463-ac492a7c-38b5-4aa5-a27f-43645cba200f.png">

Here you can log in with your existing user, e.g. the premade user:
* Username: user
* Password: user

### Registration
If you wish to create a new account, please click on the button "Create Account" on the login-page. This will take you to the register page:

<img width="454" alt="Skjermbilde 2023-04-26 kl  15 13 03" src="https://user-images.githubusercontent.com/44703456/234590169-aceecade-ca19-4619-893a-676abd7f7daf.png">

Here you can create a new account, or return to the login-page by clicking on the button labeled "Have an account?".

#### Choosing a username
Your username can be anything you like, as long as it satisfies the following requirements:
* The username is unique and not already taken
* It is not a blank string without any letters
* Does not contain any whitespaces

#### Password strength
Your password can be as simple or complex as you like. The website gives the user a hint indicating the strength of a password by considering:
* Presence of lowercase letter
* Presence of uppercase letter
* Presence of numbers
* Length of the password


<img width="455" alt="Skjermbilde 2023-04-26 kl  15 13 28" src="https://user-images.githubusercontent.com/44703456/234592386-4fc4a4d5-3589-4abb-9f57-dcc0e4978d7b.png">

<img width="515" alt="Skjermbilde 2023-04-26 kl  15 13 16" src="https://user-images.githubusercontent.com/44703456/234592421-ddf7355f-b1e5-4aaf-9e7a-978cc75aad10.png">


You may even though create a password with whatever strength you like, but we would recommend to achieve the green strength-bar. Your password cannot be empty or only consist of whitespaces.


## Navigating

After either logging in or signing up, the navigation bar on the left side of the page will be active, and the buttons will turn blue:

![Skjermbilde_2023-04-26_kl._16.53.15](uploads/348dcbf50c18a40ff1f15b0a04fe49b9/Skjermbilde_2023-04-26_kl._16.53.15.png)

You may navigate to the different pages in the application by clicking the different buttons.


## Dashboard

After authenticating, you will be redirected to the Dashboard-page. Here you will be able to:
* View incomes and expenses for a specific date
* Choose which date to display
* View a short summary of budget status at the given date

<img width="1252" alt="Skjermbilde 2023-04-26 kl  15 13 47" src="https://user-images.githubusercontent.com/44703456/234595049-96189c18-fed9-4d0d-b77b-ebea8c4edeba.png">


### Barchart

The Barchart will give a informative diagram showing how much was earned and spent on the date which you have chosen to view.

* The red bar shows transactions labeled as expenses
* The green bar shows transactions labeled as incomes


### Choosing the date

You may pick which date to display by clicking the date picker component on the top of the screen:

<img width="705" alt="Skjermbilde 2023-04-26 kl  15 14 00" src="https://user-images.githubusercontent.com/44703456/234595856-fe46d505-1439-448b-92bf-a45be01866f5.png">


## Budget

The budget-page lets you:
* Add transactions to your budget
* Edit transactions to your budget
* Delete transactions to your budget
* Adjust the upper bound for budget balance
* Adjust the start and end dates of the budget
* View a summary of the current state of the budget

<img width="1354" alt="Skjermbilde 2023-04-26 kl  15 14 18" src="https://user-images.githubusercontent.com/44703456/234596906-e50cb21c-18fa-4b05-800d-459842f56727.png">


### Budget summary

The budget summary describes the current state of your budget regarding the budget balance, budget bound, total incomes, total expenses, and budget margins:

<img width="427" alt="Skjermbilde 2023-04-26 kl  15 15 11" src="https://user-images.githubusercontent.com/44703456/234596793-16054673-b3f3-41a5-a451-ce09d08838b4.png">


### Editing budget margin and dates

You may edit the budgets upper boundary by using the slider. You may also edit the starting- and ending-date of the budget by using the date picker components:

<img width="584" alt="Skjermbilde 2023-04-26 kl  15 15 06" src="https://user-images.githubusercontent.com/44703456/234597639-1322b7a8-8ead-4125-b9bd-e0a96704a832.png">

After making your adjustments, click "Apply Changes" in order to save your changes to the budget.


### Adding transactions

<img width="430" alt="Skjermbilde 2023-04-26 kl  15 14 28" src="https://user-images.githubusercontent.com/44703456/234598686-b5c8be9c-4b1f-4ae4-a0ed-5353ef6d94aa.png">


You may add either an expense or an income by clicking the "Add Expense" button under the Expense table or the Income table. When clicking this button, a popup-window will appear where you can specify the new transaction. After filling in the input-fields, you may either save the transaction or cancel by clicking the buttons below:

<img width="383" alt="Skjermbilde 2023-04-26 kl  15 14 41" src="https://user-images.githubusercontent.com/44703456/234598627-82b4cde0-dfe4-4ed5-917c-3f11693c3507.png">


### Editing transactions

<img width="344" alt="Skjermbilde 2023-04-26 kl  15 14 35" src="https://user-images.githubusercontent.com/44703456/234604842-50e5805a-11b6-476b-a95f-f19e0fd62148.png">

You may edit a transaction by clicking the blue pen icon next to the transaction in the expense/income table. Upon clicking, a popup-window will appear which lets you edit the name, value, description, and date of the transaction. You may submit the changes by clicking on the "Save" button, or abort changes by clicking the "Cancel" button.


### Deleting transactions

If you would like to delete a transaction, you can do so by clicking the red trash bin icon next to the transaction in the expense/income table. Upon clicking, you will be prompted with a confirmation alert. By clicking "OK", the transaction will be deleted. Keep in mind that this cannot be undone later.

<img width="515" alt="Skjermbilde 2023-04-26 kl  15 14 47" src="https://user-images.githubusercontent.com/44703456/234606179-7b425e66-a5f8-46c5-9d16-6e7eba7529ae.png">


## Analytics

The analytics-page lets you view all incomes and expenses to your budget from the first transaction to the last in ascending order by date. It is intended to give you an overview of the history in terms of transactions in your budget.

<img width="1337" alt="Skjermbilde 2023-04-26 kl  15 15 28" src="https://user-images.githubusercontent.com/44703456/234607332-47cfe5f5-62a2-4a81-be5a-993236864d15.png">


### Linechart

The line chart shows both incomes and transactions as lines in a diagram. It shows the amount of spendings and earnings at given dates in ascending order by date. By moving your mouse over a node in the diagram, a little label will be shown displaying the exact amount at the given date:

<img width="1039" alt="Skjermbilde 2023-04-26 kl  15 15 46" src="https://user-images.githubusercontent.com/44703456/234607985-75521d86-37d0-4d3a-a074-986e865da61d.png">


### Barchart

The bar chart below shows you the relationship between total incomes and total expenses throughout the entire budget. The difference between this bar chart and the one under the dashboard-page is that this bar chart shows the relationship for the entire life-span of the budget, while the bar chart on the dashboard page shows the relationship for only a given date.

<img width="1078" alt="Skjermbilde 2023-04-26 kl  16 32 50" src="https://user-images.githubusercontent.com/44703456/234609092-51037387-d88d-4c81-ae25-5d6857e61361.png">


### Filtering

You may choose to display only the incomes or the expenses alone in your budget by using the buttons above the line chart. This lets you focus on one graph at a time for convenience. You can make both graphs visible again by clicking on the buttons.

<img width="1008" alt="Skjermbilde 2023-04-26 kl  15 16 01" src="https://user-images.githubusercontent.com/44703456/234609771-703c7ca9-4f3a-4883-8d4e-e5a6661d1e1d.png">


## Logging out

Should you wish to sign out of the application, you may click on the exit-button at the bottom of the navigation bar. 
<img width="54" alt="Skjermbilde 2023-04-26 kl  15 16 22" src="https://user-images.githubusercontent.com/44703456/234610158-44aad1fb-650e-4a3a-98ca-d89bf4ec025d.png">

Note that if you refresh the page, you will automatically be signed out as well.


--- 


## Questions?

If you experience any difficulties using this application, or if you have a question, do not hesitate to send a mail to one of the members in the developer team. Contact info is available at the [README-file](https://gitlab.stud.idi.ntnu.no/jorgenfinsveen/Budgeting-app/-/blob/main/README.md) in the root-directory of the application repository.




