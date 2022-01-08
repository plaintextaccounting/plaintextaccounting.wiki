Some variants of managing your income and personal taxes.

## Minimal

This variant notes only actual transfers from and to your bank account.
Income is noted as net income. Taxes are noted as an expense.

```journal
2022-01-01 Your Company
    Assets:Checking                   $1,000.00
    Income:Your Company              $-1,000.00

; repeat this every month, or whenever you get payed

2022-12-31 Tax
    Expenses:Tax                      $5,000.00
    Assets:Checking                  $-5,000.00
```

## Tax deducted from income

In Belgium, part of our income is deducted and kept by the government to
pay your taxes with. Often, too much is deducted, so you're getting money
back from taxes.

You can model this like in the minimal example, with a negative
`Expenses:Tax` or a negative `Income:Taxes`; or we can note total income
instead of net income.

```journal
2022-01-01 Your Company
    Assets:Checking                   $1,000.00 ; net income
    Assets:Accounts Receivable:Tax      $400.00 ; tax deduction
    Income:Your Company              $-1,400.00 ; total income

; repeat this every month, or whenever you get payed

2022-12-31 Tax
    Assets:Checking                   $1,200.00 ; they deducted too much
    Expenses:Taxes                    $3,600.00 ; actual taxes paid
    Assets:Accounts Receivable:Tax   $-4,800.00
```
