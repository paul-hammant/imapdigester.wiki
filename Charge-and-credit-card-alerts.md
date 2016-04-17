As you see it on the the iPhone's outlook client:

![pic of outlook on iPhone showing cc rollup](http://paulhammant.com/images/cc_rollup.jpg)

# Goal

- All credit card spending alerts rolled up into a single email

# Status

- Chase (US), Citibank (US), and American Express (US) done so far.

# TODO

I've left placeholders for [Barclaycard](https://github.com/paul-hammant/imapdigester/blob/master/digesters/charges/barclaycard_notification_digester.py), [Bank of America](https://github.com/paul-hammant/imapdigester/blob/master/digesters/charges/bofa_notification_digester.py), [CapitalOne](https://github.com/paul-hammant/imapdigester/blob/master/digesters/charges/capitalone_notification_digester.py), and [JP Morgan](https://github.com/paul-hammant/imapdigester/blob/master/digesters/charges/jpm_notification_digester.py) cards. Meaning I need help to get these working fully.

# Imperfections

The credit card companies are not helping me, as they are not passing on a unique transaction ID. Worse, while the concept of pending transactions (hold amounts) is powerful, the issuers don't send a follow-up email for when the hold amount becomes the final. That's important because the amount may change (will if you tipped in a restaurant). I previously blogged - [Scripting AmericanExpress.com To Monitor Temporary Charges](http://paulhammant.com/2015/11/08/scripting-amex-dot-com-to-monitor-temp-charges/). 

