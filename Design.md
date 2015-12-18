**1. Problem:**

Suppose you are hosting a party for some number of people. You know what and how many servings of the dishes you would want to cook, but have limited amount of spending, and would like to know how much it would cost to cook the dishes you want.

Our project allows the users to simply type in the name of dish they want to cook and the amount of servings, and automatically get the cost, and places you can shop for the ingredients in the most cost effective manner.

Several questions needs to be answered in order for our project to run successfully:

_what is the recipe?_

_what ingredients are necessary?_

_How much of each ingredient do you need?_

_How much are the ingredients?_

_Where can you get the ingredients?_

_What is the most cost-efficient way of getting the ingredients?_


**2.Solutions:**

Here are the solutions to questions stated above:

1) Searching for recipe:

* search for all recipes online, combine them to a single unified version

_pro:_ Extensive, 

_con:_ Not easy to implement, computationally expensive

* search for only several recipes available in some websites -> provide users choices on what recipe they want to use

_pro:_ Easy to implement

_con:_ Not as extensive

2) Searching/calculating how much ingredients are needed:

To get the data, we will extract the ingredients part and make the dictionary like {‘ingredient1’: [amount, unit], ‘ingredient2’: [amount, unit], …}. From this dictionary we will search the price for each ingredients in online market websites. To get the total price, multiply the number of people who eat and the sum of the common price.

* Where can you get the ingredients? -> search specific cuisine in google, find all information about ingredients and unify in a single version

_pro :_ Extensive

_con :_ Not easy to implement, computationally expensive

* if we choose a for recipe, bring the arranged information about ingredients in the websites where we get recipe information.

_pro :_ Easy to implement / Information of ingredients is in accord with recipes

_con :_ Not as extensive


3) What is the most cost efficient way of getting the ingredients?

* Search the ingredients at the google and get the results from google shopping. Then filter the stores with the distance from the user’s location.

_pros:_ can get a lot of data base

_cons:_ too much time and inefficient, not user friendly→ make users to go a number of shops for ingredients.

* According to user’s location get the list of the nearby stores and marts first, then using each mart’s on-line website find out the ingredients and budget of those

_pros:_ efficient, user can shop at one mart or big store

_cons:_ useless when user lives in suburban(not enough big marts), not include local shops.

* Getting all the local store’s catalogue and store the database into our local DB. Then according to the DB find out the adequate local stores to get the ingredients.

_pros:_ useful information for users(nearby shops), 

_cons:_ hard to get database(maybe manually), almost impossible to get every off-line information to on-line.


4) Calculating the cost without the ingredients already in possession:

*Allow users to type in the ingredients they already have and the amount, and compare with the list of ingredients needed and automatically subtract the necessary amount

_pro:_ Easy for users to get the results without the ingredients they already have

_con:_ Users would not flexibly change the amount of the ingredients according to their personal preferences. Also, they would have to type in all the ingredients they have before the search

* From the list of ingredients needed, allow users to adjust the amount flexibly. In other words, add interactive element that allows user to check off whatever the ingredient they already have.

_pro:_ Users will be able to change the amount of ingredients flexibly to fit their personal preferences. (i.e. making some dish vegetarian)

_con:_ Results will not convey ingredients that are already available.


**3. Project Structure:**


_Development Plan:_

Finally, your design proposal should include a development plan. What have you done so far, and how do you plan to proceed? How will the work be divided among the members of the team, based on how you proposed to specialize? How will you manage the interfaces between parts of the project? If you are planning to specialize, I suggest that you make some effort to ensure that all members of the team understand all parts of the design at an appropriate level of abstraction.

If your project has changed significantly since you did your project proposal, you should update it to reflect these changes (doing this sooner rather than later will help you when you go to write the final report).
