Cook Smart
Software Design Final Project Proposal
Soeun Kim, Younghwa Kim, Jong Woo Nam, and Jake (Yoontae) Jung


Project Description:

Suppose you want to cook certain dish for certain number of people on a party you are about to host. It usually is not very obvious how much of each ingredients you need to buy or how much it would cost. 

In this project, we will build a python program that helps people find recipes, as well as minimize and estimate the cost of cooking. As input, user will search name of a certain dish along with number of servings. As output, the cook smart program will search for the recipes available online, create list of ingredients needed to make the dish, estimates the minimum cost of making the dish, and suggests the places you can buy the ingredients.

Minimum Deliverable:

As a minimum deliverable, our program will be able to take a name of cuisine as input and output the recipe and estimated budget nicely for users.

Users will be able to search for a cuisine using this program and it will display the common recipe and the ingredients. Through mining the cost data available online, the program will automatically calculate the total budget to buy all of the ingredients. Depending on the number of the servings the user wants to cook, the program will proportionally calculate the budget accordingly. + ingredients you already have

The first step of the project is data mining. According to the input dish the program should find out the recipe from the search engine. We are planning to find the recipe among 2-3 big recipe websites and offer the best recipe. After getting the data from the website we will organize the data and offer ingredients information and brief recipe. 

Three Extensions:

The first extension to this project is making a feature that suggests dishes you can cook from ingredients that you already have. User would input ingredients already available for them and search for foods that could be cooked with only the available ingredients or some more ingredients. Also, if users have specific ingredients among those which is necessary for cooking, users could check what to buy and program would sum price of the only ingredients users need to buy.
Second extension to this project is making a web service that allows people to access our service over internet. Instead of having it as an executable python program stored locally, we would like to make a website that allows people to access over internet. (Flask)

Third extension to this project is offering the best way to get the ingredients of your food. The distance to the store is different and the cost of the products in each store is also different. The ingredients can be stored in one shop or in bad cases customers have chances to visit  two or more shops. Each ingredient’s price may vary among shops and the distance, traffic or parking fee can be other factors . By comparing all these variables the program recommend the optimal way. + store hours


Project Timeline:

11/6~13:We’re going to finish the minimum goal of our project, making the python program of finding recipe, and calculating the common price.
11/14~30: We will finish making the suggesting program; if the user input his address, the program will suggest the best way to buy food.
12/1~11:At this point along the project, we will decide whether to refine the minimum viable product we already made or expand the scope of our project to the three extensions mentioned above. 
12/12~17:Preparing the presentation.


Work Assignment:

Data mining recipe and ingredients - Kim and Sony
Data mining budget from list of ingredients - Jong and Jake
Address and market search (Google API) - Jake and Sony
Optimizing the cost / comparing the total cost - Jong and Kim
Graphical User Interface - Everyone
Extension - TBD

Challenges:

We have no experience on making sites or program related to web. Therefore one of the biggest problem we foresee is making our program running in web. We want to ask whether we should make our program working in web or just by python code.


Github Repo: 

https://github.com/yuntae1000/SoftDes2015-FinalProject
