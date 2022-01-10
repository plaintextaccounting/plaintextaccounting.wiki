Freelancers and larger businesses send invoices to clients to request payment. 
You may want to track, eg:

- how much is due to be invoiced
- how much has been invoiced but not yet paid
- how much has been invoiced and paid.

How to record invoices and their payments varies depending on whether the business
uses the Accrual or Cash accounting method.

## With accrual accounting

Revenue is accrued and recorded (and taxed) when the invoice is sent.
The expected payment is tracked as a receivable, which is a type of asset.

```journal
2020-02-01 * (202002ab) AB Inc. | invoice for work done
    revenues:consulting:ab     $-1000
    assets:receivable:ab        $1000

2020-02-15 * AB Inc. | receive full payment for 202002ab
    assets:receivable:ab       $-1000 = $0  ; optional: when paid in full, assert that
    assets:checking             $1000
```
<!-- mockup for badges that could be added by a lint tool. Per example might be too much. -->
![](https://img.shields.io/badge/hledger-1.24.1-brightgreen.svg)
![](https://img.shields.io/badge/ledger-3.2.1-brightgreen.svg)

## With cash accounting

Revenue is recorded only when money is actually received;
the receivable period (and invoice) are not tracked at all.

However, you may be using cash accounting yet still want to track invoices.
You can do it by using unbalanced postings:

```journal
2020-02-01 * (202002ab) AB Inc. | invoice for work done
    (assets:receivable:ab)      $1000

2020-02-15 * AB Inc. | receive full payment for 202002ab
    (assets:receivable:ab)     $-1000 = $0
    revenues:consulting:ab     $-1000
    assets:checking             $1000
```

## With estimated tax

If you're a freelancer in the US, eg, you may be responsible for 
paying estimated income taxes. Here's the above transaction,
with additional postings to track tax owed and to save for it:

```journal
2020-02-15 * AB Inc. | receive full payment for 202002ab
    (assets:receivable:ab)     $-1000 = $0
    revenues:consulting:ab     $-1000
    (liabilities:tax:us:2020)   $-150  ; estimate new taxes owed, eg 15% 
    assets:checking:tax:us:2020  $150  ; save that amount (virtually) for future tax payment
    assets:checking              $850
```

## See also
- https://en.wikipedia.org/wiki/Basis_of_accounting
- https://plaintextaccounting.org/#invoicing
- https://github.com/simonmichael/hledger/tree/master/examples/invoicing

<!-- mockup for badges that could be added by a lint tool. These would cover all examples on the page. -->
Examples tested on 2022-01-09 with:
![](https://img.shields.io/badge/hledger-1.24.1-brightgreen.svg)
![](https://img.shields.io/badge/ledger-3.2.1-brightgreen.svg)
