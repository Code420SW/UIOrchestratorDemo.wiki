broken access control

https://www.youtube.com/watch?v=dtbBxa09Fxk&t=231s

IDOR- Insecure Direct Object Reference

BOLA - Broken Object Level Access -- same as IDOR

Very common for an application to have an authorization flaw somewhere

Bringing too much data to the browser

Access to logs

https://xmind.app/m/CSKSWZ/#

security test tools

penetration test tools - won't find IDORs

Open Policy Agent

https://portswigger.net/web-security/access-control

https://portswigger.net/web-security/access-control/idor

https://portswigger.net/web-security/jwt

Impacts of IDOR Vulnerability
Exposure of Confidential Information: When the attacker will have control over your account via this vulnerability, it is obvious that an attacker will be able to come across your personal information.
Authentication Bypass: As the attacker can have access to millions of accounts with this vulnerability, it will be a type of Authentication bypass mechanism.
Alteration of Data: An attacker may have privileges to access your data and alter it. By this, an attacker may have permission to make changes to your data, which may lead to the manipulation of records.
Account Takeover: While an attacker may have multiple access to user accounts just by changing the “UID” values, this will lead to account takeover vulnerability. When one vulnerability leads to another vulnerability(like in this case), It is known as the Chaining of BUGS.
Remediation of IDOR Vulnerability 
Developers should avoid displaying private object references such as keys or file names.
Validation of Parameters should be properly implemented.
Verification of all the Referenced objects should be done.
Tokens should be generated in such a way that they should only be mapped to the user and should not be public.
Use random identifiers so that it will be a little bit hard to guess for attackers. 
Validation of user input should be properly implemented.

https://owasp.org/www-project-top-ten/

https://owasp.org/Top10/A01_2021-Broken_Access_Control/




