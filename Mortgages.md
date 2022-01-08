Buying a car or a house? You're probably getting a loan.

## Ledger / HLedger

### Paying some principal

```journal
2021-01-01 Real estate agency | Buying the house
    Assets:House:Acquisition             $100,000.00 ; your house is an asset
    Assets:Checking                      $-10,000.00 ; paying part of the house directly
    Liabilities:Accounts Payable:A Bank  $-90,000.00 ; getting a loan for the remainder

2021-02-01 A Bank | Monthly payment
    Expenses:House:Mortgage                  $100.00 ; part of the payment is interest
    Liabilities:Accounts Payable:A Bank      $400.00 ; part of the payment reduces the debt
    Assets:Checking                         $-500.00

; repeat above transaction every month, possibly with varying ratio/sum
```

### Interest-only loan

```journal
2021-01-01 Real estate agency | Buying the house
    Assets:House:Acquisition             $100,000.00 ; your house is an asset
    Assets:Checking                      $-10,000.00 ; paying part of the house directly
    Liabilities:Accounts Payable:A Bank  $-90,000.00 ; getting a loan for the remainder

2021-02-01 A Bank | Monthly payment
    Expenses:House:Mortgage                  $500.00 ; all of the payment is interest
    Assets:Checking                         $-500.00

; repeat above transaction every month, possibly with varying payment
