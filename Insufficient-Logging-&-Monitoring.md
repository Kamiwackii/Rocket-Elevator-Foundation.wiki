## Insufficient Logging & Monitoring

***

* **Identify the vulnerability in the app**  
  
     Logging is disabled in our code and Monitoring is also non-existant. What do we need to log? For the moment, we'll try to log failed attempts when submitting the forms.

* **Explain the risks**  
  
     For this category, there isn't an actual risk. It is actually meant as a security measure for preventing future attempts of breaking the security of our app. It is important enough that it made the Top10 list of vulnerabilities of OWASP 2017. With logging and monitoring, we can learn a lot more about what to expect and how to counteract.

* **What I did to fix**  
    1. Enabled logs in the [development.rb] file which is also our deployment.
    2. Added logs for the forms, when someone or something fails to submit a form.
![code1](https://puu.sh/Fz0TP/f26d59c27f.jpg)  
![code2](https://puu.sh/Fz0Us/352c8f2990.jpg)