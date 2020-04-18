## Injection

***

* **Identify the vulnerability in the app**  
  
     Everywhere in the code where there's an interaction between some user inputs and the database; there might be a vulnerability to sql injection. So for this category, I will have to go check all the controllers which had input forms. In my case, there are 3 forms: Leads, Quotes, Interventions.

* **Explain the risks**  
  
     To have an app that is vulnerable to sql injection comes with many risks. One could mess with the query as they want, fetching out of scope data, modifying data, and even execute system commands.

* **What I did to fix**  
    1. Made sure to use _params.require(:object).permit!_ for creating an entry in my form.
    2. Made sure my dropdown select boxes were also safe from the injection by separating the query from the input.
![code1](https://puu.sh/FyZkC/915059c223.jpg)  
![code2](https://puu.sh/FyZiK/b87d3e4d4a.jpg)