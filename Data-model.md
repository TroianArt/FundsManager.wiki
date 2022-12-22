![image](https://user-images.githubusercontent.com/57559998/209221931-a633688c-aee3-464b-9889-a3c504346838.png)
**User table contains:**
- User ID
- User login
- Hashed user password
**UserDetails table contains:**
- User name
- User surname
- User email
- User mobile phone
- Reference to user id in User Table
**UserBankAccount table contains:**
- Reference to user id in User Table
- Reference to bank account id in BankAccount Table
**BankAccount table contains:**
- Bank account ID
- Bank account name
- Bank account type (can be income, expense or current)
- Reference to currency id in Currency Table
**Currency table contains:**
- Currency ID
- Currency code (example: UAH for Hryvnias)
**Transaction table contains:**
- Transaction ID
- Reference to bank account id in BankAccount Table from which money are sent
- Reference to bank account id in BankAccount Table to which money are sent
- Amount of money which will be received (example: 36 UAH, if you send 1 USD)
- Amount of money which will be sent (example: 1 USD)
- Date of transaction
- Transaction description
**Data retention policy:**
Funds manager seeks to ensure that it retains only data necessary to effectively conduct its program activities and work in fulfillment of its mission.
To provide you better service we collect and process this data:
- If you register an account, we will collect and store for infinite time your phone number, email, first and last name and your password in hashed form.
- If you create a bank account, we will collect the bank account name.
- If you do transactions between accounts, we will collect the amount of money, date of transaction, transaction description and bank accounts associated with this transaction.
**You are allowed to:**
- Edit your personal information.
- Delete bank accounts and transactions associated with you