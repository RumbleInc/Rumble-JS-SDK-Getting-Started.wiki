This document reviews the protection measurements implemented by Rumble widgets and protecting against popular web vulnerabilities.
### Man in the middle attacks - Protected
> 
The man-in-the middle attack intercepts a communication between two systems allowing the attacker to view and interview within the http protocol and also in the data transferred.
Read more: https://www.owasp.org/index.php/Man-in-the-middle_attack 

**Protection Measures:** Network traffic using SSL.


### Exploitation of Authentication – Irrelevant
>This category holds various attacks that forces an end user to execute unwanted actions on a web application in which they're currently authenticated.
Read more: https://www.owasp.org/index.php/Category:Exploitation_of_Authentication 

**Protection measures:** Widgets do not use any client side authentication.

### Cross site script (Embedded Malicious Code‎) - Protected 
>Cross-Site Scripting (XSS) attacks are a type of injection, in which malicious scripts are injected into otherwise benign and trusted web sites. XSS attacks occur when an attacker uses a web application to send malicious code, generally in the form of a browser side script, to a different end user. Flaws that allow these attacks to succeed are quite widespread and occur anywhere a web application uses input from a user within the output it generates without validating or encoding it.
Read more: https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)  , https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF) 

**Protection measures:**
Content presented via the widget is extracted from static files stored on the Rumble CDN. 
These Files are processed by Rumble’s “Content Engine” which reflect public content provided to Rumble by the publisher. 

Moreover, Since content is stored as static files, content requests need no input params concatenation, which removes the vulnerability of scripting/html injection.

**Note**: It is the publisher’s responsibility to remove any malicious scripts from content transferred to Rumble.
### JS source tampering - Protected
> Javascript code sources can be tampered if provided to customers from non-secured hosting servers

**Protection measures:** Widget library (*.js code) located on Rumble secured CDN thus prevents server side tampering.

### Azure Cloud Services
Rumble services are hosted on Microsoft Azure Cloud Services which is compliant with the most restrictive security standards. 

Read more:
https://azure.microsoft.com/en-us/support/trust-center/security/
