
## Paypal conversions, reimbursements

A complicated real-world example, involving

- a business expense in a foreign currency, made with paypal
- paypal's bank transfer and currency conversion transactions
- reimbursement due from a client
- reimbursement due from business to personal, for business use of personal funds

### Detailed

Here's the fully detailed version, as an exercise:

```journal
2022-03-16 * mail-tester.com (WOOBEO) | for client
    ; txnid:6J734837CW8252237, itemid:, fromemail:, toemail:contact@woobeo.com, type:T0007, status:S
    sm:assets:online:paypal                      €-5.00 =* €-5.00
    JS:assets:receivable:cl:reimbursement         €5.00

2022-03-16 * T0300 for 6J734837CW8252237 Total price
    ; txnid:7GR54150TH923981E, itemid:, fromemail:, toemail:, type:T0300, status:S
    sm:assets:online:paypal                      $ 5.74 =* $ 5.74
    sm:assets:bank:wf:pchecking                 $ -5.74

2022-03-16 * T0200 for 6J734837CW8252237 Total price
    ; txnid:6T5967442S085784Y, itemid:, fromemail:, toemail:, type:T0200, status:S
    sm:assets:online:paypal                     $ -5.74 =* $ 0.00
    JS:equity:conversion                         $ 5.74

2022-03-16 * T0200 for 6J734837CW8252237 Total price
    ; txnid:5U407731S97694332, itemid:, fromemail:, toemail:, type:T0200, status:S
    JS:equity:conversion                         €-5.00
    sm:assets:online:paypal                       €5.00 =* €0.00

2022-03-16 * note business obligation to repay personal account
    JS:liabilities:payable:sm:reimbursement      $-5.74
    sm:assets:receivable:JS:reimbursement         $5.74

2022-03-16 * convert cw receivable from 6J734837CW8252237
    JS:assets:receivable:cl:reimbursement        €-5.00
    JS:equity:conversion                          €5.00
    JS:equity:conversion                         $-5.74
    JS:assets:receivable:cl:reimbursement         $5.74
```

register:
```
2022-03-16 mail-tester.com (WOOBEO) | for client    sm:assets:online:paypal                         €-5.00        €-5.00
                                                    JS:assets:receivable:cl:reimbursement            €5.00             0
2022-03-16 T0300 for 6J734837CW8252237 Total price  sm:assets:online:paypal                         $ 5.74        $ 5.74
                                                    sm:assets:bank:wf:pchecking                    $ -5.74             0
2022-03-16 T0200 for 6J734837CW8252237 Total price  sm:assets:online:paypal                        $ -5.74       $ -5.74
                                                    JS:equity:conversion                            $ 5.74             0
2022-03-16 T0200 for 6J734837CW8252237 Total price  JS:equity:conversion                            €-5.00        €-5.00
                                                    sm:assets:online:paypal                          €5.00             0
2022-03-16 note business obligation to repay per..  JS:liabilities:payable:sm:reimbursement        $ -5.74       $ -5.74
                                                    sm:assets:receivable:JS:reimbursement           $ 5.74             0
2022-03-16 convert cw receivable from 6J734837CW..  JS:assets:receivable:cl:reimbursement           €-5.00        €-5.00
                                                    JS:equity:conversion                             €5.00             0
                                                    JS:equity:conversion                           $ -5.74       $ -5.74
                                                    JS:assets:receivable:cl:reimbursement           $ 5.74             0
```

balance -E:
```
              $ 5.74  JS:assets:receivable:cl:reimbursement
                   0  JS:equity:conversion
             $ -5.74  JS:liabilities:payable:sm:reimbursement
             $ -5.74  sm:assets:bank:wf:pchecking
                   0  sm:assets:online:paypal
              $ 5.74  sm:assets:receivable:JS:reimbursement
--------------------
                   0  
```

### Condensed

And here's a pragmatic condensed version.
It ignores the paypal transactions and foreign currency, just noting them as comments.

```journal
2022-03-16 * mail-tester.com (WOOBEO) | for client
    ;  txnid:6J734837CW8252237, paypal outflow
    ;  txnid:6T5967442S085784Y, refill from checking
    ;  txnid:5U407731S97694332, convert from E
    ;  txnid:7GR54150TH923981E, convert to $
    JS:assets:receivable:cl:reimbursement         $5.74  ; for E5.00 mail-tester expense
    sm:assets:bank:wf:pchecking                 $ -5.74
    ; note business obligation to repay personal account
    JS:liabilities:payable:sm:reimbursement      $-5.74
    sm:assets:receivable:JS:reimbursement         $5.74
```

register:
```
2022-03-16 mail-tester.com (WOOBEO) | for client    JS:assets:receivable:cl:reimbursement            $5.74         $5.74
                                                    sm:assets:bank:wf:pchecking                     $-5.74             0
                                                    JS:liabilities:payable:sm:reimbursement         $-5.74        $-5.74
                                                    sm:assets:receivable:JS:reimbursement            $5.74             0
```
balance -E:
```
               $5.74  JS:assets:receivable:cl:reimbursement
              $-5.74  JS:liabilities:payable:sm:reimbursement
              $-5.74  sm:assets:bank:wf:pchecking
               $5.74  sm:assets:receivable:JS:reimbursement
--------------------
                   0  
```
