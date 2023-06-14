This is the fuzziest and less commonly addressed vulnerability since it pits the creativity of the attacker to construct something from the data elements exposed by the client. The PortSwigger article [Insecure direct object references (IDOR)](https://portswigger.net/web-security/access-control/idor) article describes IDOR as:

> Insecure direct object references (IDOR) are a type of access control vulnerability that arises when an application uses user-supplied input to access objects directly. The term IDOR was popularized by its appearance in the OWASP 2007 Top Ten. However, it is just one example of many access control implementation mistakes that can lead to access controls being circumvented. IDOR vulnerabilities are most commonly associated with horizontal privilege escalation, but they can also arise in relation to vertical privilege escalation.


These elements include:
- code
- tokens
- items saved to the browser store
- component data

Here is a mind map of all types of IDOR attack techniques:
<img width="700" alt="IDOR Techniques" src="https://github.com/Code420SW/UIOrchestratorDemo/assets/97139631/8c790e05-dd56-4d6b-9b6f-ded74740cbb3">
<br />[Source](https://xmind.app/m/CSKSWZ/#) 