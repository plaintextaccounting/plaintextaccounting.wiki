Buying a car or a house? You're probably getting a loan.

## Ledger / HLedger

```journal
2021-01-01 Real estate agency | Buying the house
    Expenses:House:Acquisition           $100,000.00 ; you may want to keep this as an asset instead
    Assets:Checking                      $-10,000.00 ; paying part of the house directly
    Liabilities:Accounts Payable:A Bank  $-90,000.00 ; getting a loan for the remainder

2021-02-01 A Bank | Monthly payment
    Expenses:House:Mortgage                  $100.00 ; part of the payment is interest
    Liabilities:Accounts Payable:A Bank      $400.00 ; part of the payment reduces the debt
    Assets:Checking                         $-500.00

; repeat above transaction every month, possibly with varying ratio/sum
```
