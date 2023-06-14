### Overview
The [Open Worldwide Application Security Project (OWASP)](https://owasp.org/about/) is an open community dedicated to enabling organizations to conceive, develop, acquire, operate, and maintain applications that can be trusted. Their mission statement is: No more insecure software.

Periodically OWASP publishes their [Top 10 Web Application Security Risks](https://owasp.org/www-project-top-ten/) survey. In the 2021 survey the Broken Access Control category jumped to the top of the list.

<img width="700" alt="OWASP Top 10" src="https://github.com/Code420SW/UIOrchestratorDemo/assets/97139631/eecfc835-0967-4abf-a7bc-8fed727742a5">


This is a broad category covering 34 dimensions which are detailed [here](https://owasp.org/Top10/A01_2021-Broken_Access_Control/). QWASP defines Broken Access Control as:
<br />
> Access control enforces policy such that users cannot act outside of their intended permissions. Failures typically lead to unauthorized information disclosure, modification, or destruction of all data or performing a business function outside the user's limits.
<br />
The page lists common access control violations, prevention methods, and links to additional resources.

PortSwigger is another source of security information. They cover Broken Access Control in simpler terms here: [Access control vulnerabilities and privilege escalation](https://portswigger.net/web-security/access-control) that includes the statement:
<br />
> Broken access controls are a commonly encountered and often critical security vulnerability. Design and management of access controls is a complex and dynamic problem that applies business, organizational, and legal constraints to a technical implementation. Access control design decisions have to be made by humans, not technology, and the potential for errors is high.
<br />

The PortSwigger article defines three types of access control issues which are covered in these sections:
- [Vertical Access Controls](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Vertical-Access-Controls)
- [Horizontal Access Controls](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Horizontal-Access-Controls)
- [Insecure Direct Object Reference](https://github.com/Code420SW/UIOrchestratorDemo/wiki/Insecure-Direct-Object-Reference-(IDOR))

There is a good YouTube recording from NDC Security 2023 on the subject: [What happens if I change this URI… oooooh - Halvor Sakshaug](https://www.youtube.com/watch?v=dtbBxa09Fxk&t=231s)