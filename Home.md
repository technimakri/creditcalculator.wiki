## Program functions
The program can calculate any one of the below parameters for annuity loans, given the annual interest rate and the other two remaining parameters.
*Principal loan amount
*Count of periods the loan occurs over
*Payment amount per loan period
It can also calculate the payment amount for a differentiated loans given when type is specified as differentiated, however it cannot calculate other parameters as by nature, differentiated loans have varying monthly payments.

## Instructions
The program should be run from the command line. The required output parameter should not be specified. The parameters and their accepted arguments are specified below:
* `--type` Accepts `annuity` or `diff` for the loan type
* `--principal` Accepts an integer for the principal loan amount
* `--interest` Accepts a float value, without a percentage sign for the annual interest. e.g 12.5% would be `12.5`
* `--periods` Accepts an integer for the total count of periods over the duration of the loan

## Output
The program will return the unspecified parameter along with the cost of the loan (overpayment). If the arguments were not specified correctly the program will print *"Incorrect parameters"* and terminate.

 