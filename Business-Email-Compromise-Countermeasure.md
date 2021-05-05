# Problem:
A large number of users are falling to business email compromises.
They are responding to emails from internal executives or partners to either
make payments to new accounts
change existing bank accounts to new bank accounts for existing payees.
large amount of money is being pilfered and the current control set is not effective.
Most attackers have compromised partner accounts.  If they had compromised the victim, they can readily change the 


# Solution:

Some machine learning algorithms / AI / natural language processing on the Office 365 / exchange server side to filter or alert out some business email compromise attacks.

Some of these requests may be legitimate notifications and activity.  Please buy XYZ, sell ABC, credit account QXY. Let me know how cash to deposit, etc.

We are not looking to stop all attacks. This assumes that you have protected and train your staff to stop internal compromise.  It is more targeted at external partner compromises.

Currently, suspect spam emails have a warning sticker on them.  
![Sample of warning email](https://gcits.com/wp-content/uploads/PhishingEmailWithWarning.png)


Rather than stick on an external email warning, like the big exchange header/footer templates.  

Then we run a wizard or workflow to push people down the right process.

We could have a flag / notification client side and then kick off a flow like process for end-users.  We could standard business process templates that small / medium / large customers could remind users on what to do.  

It may involve calling back end requestors, etc.   Have a process / reminder to do the out of band validation check, video conference or in life call with the sender to verify details.  Not sure how much of this is inside an Azure/Office 365 tenant, what could be served / run out of Microsoft world.

This sounds rather random - it is a work in progress, I'm working on trying to visualize this and put some UX flows / back end data flows into Github or something.


## Potential Markets:

One area that is big in Hong Kong is private office / family office and these guys are getting electronically scammed.  Lots of space/opportunity to protect those folks.  The banks aren't going to really help, as the problem belongs to the end user.


## next steps:
fix up flow.
Reach out to Microsoft, as they will have the ability to run analytics across the email messages.
See if government or industry bodies will support.
I'm assuming Microsoft will have product teams and managers that look after various things.

There is a managed defender for partners, so you can see Microsoft defender alerts against certain tenants. Then import this data into your SIEM solution.


## Links:
https://www2.deloitte.com/us/en/pages/advisory/articles/five-ways-mitigate-risk-business-email-compromise.html
See step (5).

many of the technical controls are email server side, that Office 365 would normally cover.

### Technical controls:
https://www.techrepublic.com/article/how-to-protect-your-organization-against-business-email-compromise-attacks/
https://www.proofpoint.com/us/threat-reference/business-email-compromise