This dashboard demonstrates the count of employees by month name in the Persian calendar.
Data source is EmployeeList.xls
At first, I calculated the age of each employee. To do this, I used the Dim date table and converted it to the Persian calendar. 
I used these Daxes formulas in this small project: BirthdateKey2 = int ( SUBSTITUTE(EmployeeList[BirthDate],"/", ""))
Made relationship between DimDate and Employee list Miladi_Birthdate = RELATED('DimDate (2)'[MiladiDate])
For calculating the age: Age_Dax = DATEDIFF(EmployeeList[Miladi_Birthdate],TODAY(),YEAR)
The dashboard shows that most people born between 1350 and 1360 were born in Shahrivar, which corresponds to September. 
This is because many parents changed their children's birthdates to a date before September so that they could start school one year earlier.

for sales by years dashboard , I used these Dax formulas:

DateKey = INT(FORMAT(DimDate[FullDateAlternateKey],"YYYYMMDD"))
CalendarYear = INT(FORMAT(DimDate[FullDateAlternateKey],"YYYY"))
MonthNumberOfYear = INT(FORMAT(DimDate[FullDateAlternateKey],"MM"))
EnglishMonthName = FORMAT(DimDate[FullDateAlternateKey],"MMMM")
DayNumberOfMonth = INT(FORMAT(DimDate[FullDateAlternateKey],"DD"))
BirthdateKey2 = int ( SUBSTITUTE(EmployeeList[BirthDate],"/", ""))
Miladi_Birthdate = RELATED('DimDate (2)'[MiladiDate])
Age_Dax = DATEDIFF(EmployeeList[Miladi_Birthdate],TODAY(),YEAR)
PurchaseDateKey = INT(FORMAT(Sales[Purchase Date],"YYYYMMDD"))
Data source is Power-BI-Dataset.xls
