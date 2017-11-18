I want to enhance the 'charges' digester to process CapitalOne spending notifications too, I need to see a raw email from CapitalOne informing a cardholder of a spend.

Charges digest emails look like this (pic taken on an iPhone 5 SE in the Outlook app):

![](http://paulhammant.com/images/cc_rollup.jpg)

^ Imagine 'Cap1' lines amongst Citi, Chase and Amex :)

_What to do:_

1. Go get a CapitalOne credit card
2. Register for email alerts
3. Buy something
4. go to the email in your Desktop email client, and view the "original source" of the email
5. Copy/paste that raw source into a new file in Notepad, Atom, Sublime (etc).
6. In that text file, carefully replace the last four digits of your credit card with 9999
7. Similarly, word-replace **your** email address to foo@example.com
8. Same for anything else you think identifies you, or your email account, or your card, or your possibly weird purchasing habits
9. Without changing anything else (especially not line endings or format), put it in a .txt file and email 
it **as an attachment** to me - paul@hammant.org. No, not a PDF or a pic, or text inlined in the body of the email - **as a plain text attachment please.**

I'll take it and write the digester without checking it into Git or passing it to anyone else.  I'll email you back when it's done and maybe you can test it out :)



