**Final Structure Flow**
***


**1. Search**

The user searches the food, the program finds the recipe webpages with using 'food2fork.com'. We chose 4 webpages that we can use. The program reads that webpage, and get the recipe. And the user fills in the number of people who eat. Then, the program calculates the needed amount of ingredients, and will show the ingredients.

**2. Get Cost**

Using the the data of ingredients are divided into ingredients' name list, amount list, and unit list. The program find the price of the ingredients using that 3 lists. At first, we wanted to compare 2 or 3 grocery stores' price. But it was hard to extract the price data from most grocery stores webpage. So, we only use Walmart's data. And for the vegetables, 'foodcoop.com' was used. If both of these pages don't have the price data of ingredients, 'iherb.com' is used for the searching. The program get the proper amounts of the groceries. For example, if you want to 5oz of eggs, but the mart sells 3oz of eggs for a package, then the program suggests 2 packs of 3oz of eggs. The estimated cost will round up the smallest unit.

When the user searches the food, the program will search for the price data of ingredients. When the program getting cost, the data of ingredients will cache on the database. So, the user searches another food later, this program will find the price in the database first. It will be decrease the searching time. If there's no data on the database, then the program will use web searching code again.

**3. Find Stores**

After announcing the cost, the program will suggest the grocery stores which are near the customer. The customer's location data is already in the program. We wanted to make the user input his position and the limit distance at first, but the time was not enough. The limit distance is set 1800m. After find stores near the user, the program extracts the stores for the 2 conditions with the database. 2 conditions are the stores' presence in the database, and the ingredients' presence in that store. After extracting, the program will show the name of store, the distance from the user, and the driving time. 
