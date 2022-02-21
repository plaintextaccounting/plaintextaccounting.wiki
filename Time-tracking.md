You can track time using the standard PTA journal format. Eg with h/ledger, using non-balanced postings for convenience:

```journal
2022-01-01
   (time:work)   2h
   (time:rest)   1.5h
   (time:play)   2.5h
```

With beancount:

```beancount
2000-01-01 open Equity:Time
2000-01-01 open Expenses:Time:Work
2000-01-01 open Expenses:Time:Rest
2000-01-01 open Expenses:Time:Play

2022-01-01 txn
   Expenses:Time:Work   2 HRS
   Expenses:Time:Rest   1.5 HRS
   Expenses:Time:Play   2.5 HRS
   Equity:Time
```

Or timeclock format (ledger, hledger), which tracks clock-in/clock-out precisely:

```timeclock
i 2009/03/27 09:00:00 projects:a
o 2009/03/27 17:00:34
i 2009/03/31 22:21:45 personal:reading:online
o 2009/04/01 02:00:34
i 2009/04/02 09:00:00 projects:b
o 2009/04/02 17:00:34
```

Or timedot format (hledger), good for approximate/visual time logging (each dot is a quarter hour):

```timedot
2016/2/1
fos:haskell   ....
biz:research  .
inc:client1   .... .... .... .... .... ....

2016/2/2
biz:research  .... ..
fos:hledger   .... .... ....
fos:ledger    0.25
fos:haskell   .5
inc:client1   2
```

## See also

- https://www.ledger-cli.org/3.0/doc/ledger3.html#Time-Keeping
- https://hledger.org/hledger.html#timeclock-format
- https://hledger.org/hledger.html#timedot-format
- https://plaintextaccounting.org/#time-logging
- https://plaintextaccounting.org/#time-tracking
