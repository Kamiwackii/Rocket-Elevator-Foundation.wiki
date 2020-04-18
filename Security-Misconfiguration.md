## Security Misconfiguration

***

* **Identify the vulnerability in the app**  
  
     Before this week started, my app was poorly configured (and still is for most part), a few things that could catch the eye would be like how an undefined path current leads to an "Route Error" page instead of a proper 404 for instance.. And that may or may not reveal potential weaknesses in my app.

* **Explain the risks**  
  
     Having security misconfiguration is something that comes by default, as in, default values of the components are a misconfiguration. This means that attackers will have more chances to penetrate the app. This could lead to many different risks already explored in different section of this documentation(wiki). (...and as of writting this, i realized this is also a security misconfiguration to leave documentation like this in the open but that's another story).

* **What I did to fix**  
    1. Modify(or Remove) the default active admin login
    2. Change our deployment to production instead of development to make the "Route Error" page disappear.
    3. Modify the 404.html file to make sure it doesn't show information that could be used against us
![code1](https://puu.sh/Fz1VR/f9c1ca8a2b.jpg) 