## Using Components with Known Vulnerabilities

***

* **Identify the vulnerability in the app**  
  
     Let's not lie, every component has vulnerabilities, and this why we'll need to limit our components and choose them carefully. Since our deployment server, database server, language, and framework are fixed, the other components we can look at can be the gems that's we are using. 

* **Explain the risks**  
  
     the risks here are very flexible, depending on what vulnerabilities each components comes with, some more impactful than others. For example, a few weeks ago, this vulnerability was found in the code and it had a moderate severity and it falls under the XSS category.
![vulnerable component 1](https://puu.sh/FyWeo/1c28e451bb.jpg)

* **What I did to fix**  
    1. For the above case, we had to update our [gemfile.lock] file.
    2. For another case, we have found unused gems in our [gemfile] file, so we removed them, and rebundled our app.