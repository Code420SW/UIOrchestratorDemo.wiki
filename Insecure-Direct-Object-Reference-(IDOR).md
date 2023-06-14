This is the fuzziest and less commonly addressed vulnerability since it pits the creativity of the attacker to construct something from the data elements exposed by the client. The following references should be reviewed to gain clarity on what IDOR encompasses.

The PortSwigger article [Insecure direct object references (IDOR)](https://portswigger.net/web-security/access-control/idor) article describes IDOR as:

> Insecure direct object references (IDOR) are a type of access control vulnerability that arises when an application uses user-supplied input to access objects directly. The term IDOR was popularized by its appearance in the OWASP 2007 Top Ten. However, it is just one example of many access control implementation mistakes that can lead to access controls being circumvented. IDOR vulnerabilities are most commonly associated with horizontal privilege escalation, but they can also arise in relation to vertical privilege escalation.

OWASP provides this cheat sheet: [Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

Wikipedia has links to great articles about IDORs found in the wild: [Insecure direct object reference](https://en.wikipedia.org/wiki/Insecure_direct_object_reference)

Here is a mind map of all types of IDOR attack techniques:
<img width="700" alt="IDOR Techniques" src="https://github.com/Code420SW/UIOrchestratorDemo/assets/97139631/8c790e05-dd56-4d6b-9b6f-ded74740cbb3">
<br />[Source](https://xmind.app/m/CSKSWZ/#) 


Impacts of IDOR Vulnerability
- Exposure of Confidential Information:<br />When the attacker will have control over your account via this vulnerability, it is obvious that an attacker will be able to come across your personal information.
- Authentication Bypass:<br />As the attacker can have access to millions of accounts with this vulnerability, it will be a type of Authentication bypass mechanism.
- Alteration of Data:<br />An attacker may have privileges to access your data and alter it. By this, an attacker may have permission to make changes to your data, which may lead to the manipulation of records.
- Account Takeover:<br />While an attacker may have multiple access to user accounts just by changing the “UID” values, this will lead to account takeover vulnerability. When one vulnerability leads to another vulnerability(like in this case), It is known as the Chaining of BUGS.

Remediation of IDOR Vulnerability 
- Developers should avoid displaying private object references such as keys or file names.
- Validation of Parameters should be properly implemented.
- Verification of all the Referenced objects should be done.
- Tokens should be generated in such a way that they should only be mapped to the user and should not be public.
- Use random identifiers so that it will be a little bit hard to guess for attackers. 
- Validation of user input should be properly implemented.
