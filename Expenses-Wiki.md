Welcome to the expenses-report wiki!

If you wish to submit feedback for this program [Click Here](https://2pnrj6x0dch.typeform.com/to/McbBvsXy) to complete a short survey


# Expense Report Program
This program is a simple expense program for staff members to input trip costs and other expenses. The total can then be summarised with a permitted maximum refund of $50 trip costs, per trip, other expenses will be fully refunded to the staff member too. Once confirmed, a VAT of 20% for the full costs will be calculated for reimbursement to company via tax rebates.

# Installation and Requirements
Visual Studio is required to run the program and will need to be installed prior. Once Visual Studio is installed, download the code as a zip file and unzip in the chosen location. Open 'expenses_report.sln' this will open in visual studio, when ready click run to start the program. 

# Restrictions
- There are 4 staff members to choose from with a staff ID of 1001 - 1004 associated with them. 

- Trips and Expenses are limited to a maximum of 10 and an amount of $500 each.

- Files will be Saved as a txt file and a name of the staff member chosen eg: 'kieran.txt'.

# Customisations
If you wish to change staff names go to the start of 'program.cs' and find 'sNames' string array and modify the names there.
<img width="1343" alt="sName screenshot " src="https://github.com/KieranMcCaul/expenses-report/assets/105455292/48ef5fa6-1766-4b0f-b64e-5cfcdb822dae">

To change the $50 allowance for each trip, go to 'Calculations.cs' and find 'iRefund' integer for any changes.
<img width="1343" alt="iRefund Screenshot" src="https://github.com/KieranMcCaul/expenses-report/assets/105455292/c1754638-1c7d-41de-aa19-04be0b7566d1">


# Troubleshooting
- if using straight out of the zip file .Net 7.0 is required, any lower version using the program will need to set up a new project in Visual Studio and move 'Project Files' folder into the the new projects area, this may replace the 'program.cs'.
<img width="1343" alt="Files Screenshot" src="https://github.com/KieranMcCaul/expenses-report/assets/105455292/39349b67-9811-4e11-ab17-736b2c8bcf40">


- User input such as a selection numbers are used to represent the choices, entering an invalid number or character will return an error.

- When entering trip and expense costs limit these to 2 decimal places, 3 will return an error.

[Survey](https://2pnrj6x0dch.typeform.com/to/McbBvsXy)
