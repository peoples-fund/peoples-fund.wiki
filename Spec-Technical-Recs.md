Approved by _________ on ________


# Introduction

These are the requirements for the version of the website for the autumn 2016. Future requirements - for when the application process opens (probably during 2017) - are stored in a separate document

Please note that these requirements may change in the future. This may result in data loss and other consequences in the future if we (for example) change technical systems. For more information about risks, please see a separate document


# Functional requirements

## Website profile/login
* Priority: High
* Description: People are able to not only view the website but also create a log in

### Storage of user information

Name | Priority | Notes
---|---|---
Email | Essential |
Password | Essential |
Membership | - | See below
Country | Low |
Gender | Low |
Age | Low |
TBD: More? |

### Website Membership
* Priority: High
* Description: A user who has a login can become a member. The membership status will be stored in a database. This will be the important interface to the future functionality* when we want users to vote, and when we want people to search for funds

The categories that we want for logged-in users:

User group | Notes
---|---
Admins |
Members |
Non-members | 

(Applicants for funds can be members or non-members)

## Recurring payments
* Priority: High
* Description: Payments that are 
* Risk at system change: 

### Recurring payments visible for admins
* Priority: Medium
* Description: Admins can see if a user is currently a member
* Limitation: Please note that this does not cover a nice presentation, for example the admin may not be able to get a list of all current members. If we want this functionality it's best to put into a separate requirement. This requirement - as with other reqs - only covers the most basic functionality, in this case the possibility to see if a user is making recurring payments

### Recurring payments visible for user
* Priority:

### Connecting recurring payments to membership
* Priority: (Tord's guess: High)

### Different recurring payment amounts depending on country
* ***Question: How many groups of countries do we want?***
* ***Question: Do we still want memberships without payments?***

### Yearly payments
* Priority: Medium
* Description: Payments are done each year instead of each month to decrease overhead

### Storing history of recurring payments for each user

## Making one-time donations

### Connecting one-time donations to membership

### Storing history of one-time donations for each user
* Priority: Low/medium
* Description: 

### One-time donations visible for admins
* Priority:

### One-time donations visible for user
* Priority:

## Stripe integration for payments (both recurring and donation)
* Priority: High
* Description: 


# Non-functional requirements

## Security

Credit card information will not be stored by us
