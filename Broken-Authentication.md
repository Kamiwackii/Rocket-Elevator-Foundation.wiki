## Broken Authentication

***

* **Identify the vulnerability in the app**  
  
     The default password requirement from devise/active admin is very weak; requiring only 6 characters.

* **Explain the risks**  
  
     If the passwords of our users(admins/employees) are weak, attackers will have an easy time cracking password and gain access to what that user has access to. Hopefully you already understand the risks of having that happen. In case you might not know, here's a few things this can lead to: money laundering, social security fraud, identity theft, disclosure of legally protected highly sensitive information and/or data.

* **What I did to fix**
    1. Add a method in the Employee controller to validate a more complex password (in this case, we'll be going for a 12-60characters, 1 upper, 1 lower, 1 digit, 1 special character)
    2. Change the seed so the seeded employees also have a valid password that conforms to the new requirement