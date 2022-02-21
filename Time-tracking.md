You can track time with the journal format, supported by all PTA tools. Eg with h/ledger, using unbalanced postings:

```journal
2022-01-01
   (time:work)   2h
   (time:rest)   1.5h
   (time:play)   2.5h
```

You can use the timeclock format supported by Ledger and hledger, which tracks clock-in/clock-out precisely:

```timeclock
i 2009/03/27 09:00:00 projects:a
o 2009/03/27 17:00:34
i 2009/03/31 22:21:45 personal:reading:online
o 2009/04/01 02:00:34
i 2009/04/02 09:00:00 projects:b
o 2009/04/02 17:00:34
```

You can use the timedot format supported by hledger, easier for approximate/retroactive time logging (each dot is a quarter hour):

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

- https://plaintextaccounting.org/#time-logging
- https://plaintextaccounting.org/#time-tracking
