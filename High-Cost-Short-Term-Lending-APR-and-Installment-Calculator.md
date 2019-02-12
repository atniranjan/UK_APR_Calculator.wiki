# **Welcome to the UK_APR_Calculator wiki!**
Contact me for any queries at my email address: atniranjan@gmail.com with subject line "UK APR Calculator".

## **Installment Calculation Logic:**
This application can be used for the High-Cost Short-Term Credit (HCSTC) market, including payday loans, in the UK for calculating monthly installment amount and APR. You have to give the input data for the following:
1) Loan Amount
2) Interest Rate
3) Loan Tenure or Number of Repayments in Months. (As of now it is made for months. It can be further customized by week)
4) Payment Start Date in MM/DD/YYYY format. This is used to calculate number of days for which we calculate the interest amount using formula principal * interest rate * number of days in period.

With these inputs, you will get the Equal (monthly) installment (EMI) amount and APR.

It uses the principles of Goal Seek. 
1) We assume an EMI amount (X) and calculate simple interest amount for first month. The EMI consists of 2 components i.e. Principal and Interest amount. When we subtract the interest amount from EMI, we get the principal amount repaid (Y) in first month's payment. i.e. Y = X - interest for the period 

The principal amount for 2nd month = LoanAmount - Y 
The above method is iterated for the given number of repayments and the last period's principal amount should be 0 for the right EMI amount. There is high chance that your guessed EMI amount may result in a positive number or negative number. You have to either increase or reduce this guessed EMI amount until you make the last principal amount to zero.

For calculating the EMI, what I am doing is, make sure that the principal amount is zero, after loan tenure. The equation described in simple form as - for what EMI amount, the principal amount is zero after loan tenure.

## **APR Calculation Logic:**
We assume the APR this time and calculate present value for each period. The number of days is cumulative number for each period. You loop until you get Loan Amount - Total Present Value = 0. If it is not zero, you adjust the APR and loop again.

I believe I made it simple enough for you. There are so many complex calculations available in FCA website, but if we  look at this algebra equation the other way around, it is simple. Use the computation power of computer and get it done.

