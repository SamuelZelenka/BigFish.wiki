The user account is data stored server side to allow Adding users to teams and inspect other accounts.

One should be able to Add users to a team by Email or angler name. To allow multiple people to have the same name a tag suffix will be generated for each user.

User tags will be generated using random numbers 0-9999. We do not want to make make them sequential as it may give the impression of not being number 1 or lack of users on app. All random makes it more fair per user. 

Email and password will be encrypted using the extended tiny encryption algorithm (XTEA) to ensure data is sent securely between client and server as well as prevention of leaks.

Catach reports, Session and tournaments will be stored on the user account to allow swapping devices without loss of progress.

Back-end support for handling accounts:
Add new Account
Delete Account
Retrieve account
Store account data


Account Data contains:
Name
User Tag
Email
Password
Encryption Key
Catch Reports
Sessions
Tournaments


