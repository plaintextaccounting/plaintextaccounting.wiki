Some notes on recurring questions about dates.

## When does a transaction really happen ?
Transactions often have two dates of interest, or even more than two.

A common example: you record a purchase you made on friday (purchase date) but according to your bank the transaction happened on monday (clearing date).

Or: if you import bank data to your journal, your journal will have the bank dates. In some cases you might want to record the actual purchase date, for your own information.

## Which date(s) should I record ?
Recording "your dates" (dates the transaction was initiated) is usually more meaningful to you and easier to reconcile with your memory and life events.

Recording "bank dates" (clearing dates) makes reconciling with the bank easiest.

Recording both dates (in one of several ways) gives the complete picture, but is more effort.

You should decide which dates matter to you and how accurate you need to be.  Does a day or two disagreement between your journal and bank dates matter ? If it does, then you may want to put in the extra bookkeeping effort to record both. Here's a lazy strategy: don't bother making dates match perfectly, until you're having trouble reconciling; then make them more precise to help find the error.

## How to record multiple dates ?
Say you had a medical expense on Jan 1st, and it clears on Jan 8th. 
Here are several common ways to record it, followed by a [summary](#summary):

### 1. Pending account
```journal
2022-01-01
    liabilities:doctor    -50 = -50
    expenses:health        50

2022-01-08
    assets:checking       -50
    liabilities:doctor     50 = 0
```

The amount due to, but not yet received by, the doctor is tracked as a liability (a debt not yet settled). 
If money was flowing in the other direction, it would be tracked as an asset (an expected payment not yet received). 
The liability is marked paid on the transaction clearing date. 
You can optionally use balance assertions (`= -50` and `= 0` above) to document and assert the debt's starting balance and when it is fully paid off.
(These are just example entries, if `equity:transfers` makes more sense to you, use that.)

Downsides:
- For common/reliable/relatively quick transactions, recording and reporting these payable/receivable accounts may not be worth the hassle.

### 2. Posting date
Available in Ledger/hledger.

Ledger:
```journal
2022-01-01
    assets:checking       -50  ; [2022-01-08]
    expenses:health        50
```
hledger: either the above or:
```hledger
2022-01-01
    assets:checking       -50  ; date:2022-01-08
    expenses:health        50
```

```cli
$ ledger reg expenses  # shows 1/1
$ ledger reg checking  # shows 1/8
```

The date in square brackets in a posting comment is called a "posting date", meaning "specific to this account line item". It gives this account's posting a different date from the overall transaction.

Downsides:
- Between 2022-01-01 and 2022-01-08 above, money is "in limbo" and the accounting equation will not be balanced.
- This is not part of traditional double entry bookkeeping.

### 3. Effective/auxiliary/secondary date
Available in Ledger/hledger.

```journal
2022-01-01=2022-01-08
    assets:checking       -50
    expenses:health        50
```
```cli
$ ledger reg expenses              # shows 1/1
$ ledger reg checking --effective  # shows 1/8
```
The first date, left of the equals sign, is the primary transaction date. 
The second date, right of the equals sign, is called effective date or auxiliary date by Ledger (secondary date by hledger). 
Ledger uses the primary date by default, and the other date if run with the `--effective` / `--aux-date` flag
(`--date2` is the preferred flag name in hledger).

Downsides:
- The interpretation of these flags and dates is up to you. Others will interpret them differently.
- They split reports into two modes; you must remember to use the right flag.
- This feature may or may not combine as you want with all other features (auto postings..).
- This is not part of traditional double entry bookkeeping.

### 4. A note
Just a note, for your own information, in the description:
```journal
2022-01-01 doctor, cleared on the 8th
    assets:checking       -50
    expenses:health        50
```
or as an ordinary comment:
```journal
2022-01-01
    assets:checking       -50  ; cleared on the 8th
    expenses:health        50
```
or a custom tag:
```journal
2022-01-01
    assets:checking       -50  ; cleared-date:2022-01-08
    expenses:health        50
```

### Summary
- For routine transactions where the clearance delay doesn't matter, just pick the most useful date as the transaction date (yours or the bank's). Optionally add a note for your information.
- For important transactions that will take a long time to clear/get paid off, track the amount with a [pending account](#1-pending-account)) (an "accounts payable" liability, or "accounts receivable" asset).
- For transactions that clear relatively quickly, h/ledger users can add a [posting date](#2-posting-date) on the account that clears later, making register reports more accurate.
- If you like the effective/secondary date feature, that's available in h/ledger also.

## What if a transaction's dates fall in different files ?
If you split your journal file by year, you might make a purchase at year end that clears in the next year. 
This can complicate your end-of-year closing balances / start-of-year opening balances. 
Use a pending account in this situation.

```journal
; 2021.journal

2021-12-30
    liabilities:doctor    -50 = -50
    expenses:health        50

; The liability appears in year-end closing balances, if you record those:
2021-12-31
    liabilities:doctor     50 = 0
    equity:opening/closing balances
```
```journal
; 2022.journal

; The liability appears in next year's opening balances:
2022-01-01
    liabilities:doctor    -50 = -50
    equity:opening/closing balances

2022-01-08
    assets:checking       -50
    liabilities:doctor     50 = 0
```

## See also
- https://www.ledger-cli.org/3.0/doc/ledger3.html#Effective-Dates
- https://hledger.org/hledger.html#secondary-dates
- https://hledger.org/hledger.html#posting-dates
- https://hledger.org/hledger.html#close-and-balance-assertions
