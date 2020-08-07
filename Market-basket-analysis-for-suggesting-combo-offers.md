Welcome to the Marketing Analytics wiki!

Here we will go though an detailed analysis of a cafe coffee shop purchases and suggest some combo offers by using Market Basket Analysis. 

Problem description: 
The owner of the restaurant wants to use his **point of sale data** to come up with a set of recommendations that can help his Café Chain increase his revenues.We do not have the customer level data here. 

Lets know the data we have from data dictionary. 









# Exploratory analysis for point of sale data - 

for better visual details follow the below link on Tableau public.
[Tableau page for cafe coffee chain](https://public.tableau.com/profile/ipsita6425#!/vizhome/MarketbasketAnalysis_15918635427700/MBAforcoffeecafe)

EDA... ### coffee chain findings ... 

Coffee shop point of sale invoice gives information about- Item description, time, quantity, rate, tax, discount, total amount and category.
Coffee shop gains most of its  income by selling tobacco, food and beverage. Tobacco is most expensive as compared to food and beverage, because even after selling  more quantity of food and beverage compared to tobacco the shop receives more income through tobacco. 
Highest tax are being paid on tobacco where as highest discount is given on food items.

![EDA1](https://user-images.githubusercontent.com/44000865/89681836-57de1680-d913-11ea-8efc-65751a1c15a3.png)

Only 551 merchandise items are sold  in the entire year. These are the least sold items among all other items.  
More discounts are given on Merchandise compared  to wine and miscellaneous items, but these items are sold more compared to merchandise items.
Shop should focus more on sales of tobacco, food, beverage and liquor.

![EDA2](https://user-images.githubusercontent.com/44000865/89682293-1e59db00-d914-11ea-86b2-4e7397779be7.PNG)

## # Most frequently purchased items in each category and their quantity  sold  in a year 

![EDA_F6](https://user-images.githubusercontent.com/44000865/89682456-637e0d00-d914-11ea-80c1-66d5016fb0bb.PNG)

![EDA_F2](https://user-images.githubusercontent.com/44000865/89682502-7690dd00-d914-11ea-9b89-75273dd2ec56.PNG)
![EDA_F3](https://user-images.githubusercontent.com/44000865/89682556-890b1680-d914-11ea-858c-66fad6b6350a.PNG)
![EDA_F4](https://user-images.githubusercontent.com/44000865/89682565-8e686100-d914-11ea-9f61-33a5d6d4ef03.PNG)
![EDA_F1](https://user-images.githubusercontent.com/44000865/89682591-94f6d880-d914-11ea-9a0b-ca141c71eb5b.PNG)


Exploratory analysis gives more idea about  most frequently purchased tobacco, liquor, food, beverage and wine items. Nirvana hookah single is the highest sold quantity and most frequently sold item in the shop. We can say it most popular item.  

# Trends in consumer behaviour over different times

From 10am to night 1am, there is a very high upward trend in purchases at the shop. 
Tobacco, food and beverage are frequently bought through out the day and have high upward trend.  
Tobacco sales takes a pic at 4pm to 6pm in the evening, & then at 9pm to 12am night time.
Food has a high demand till 8pm and beverage till 7pm, after which food and beverage are ordered less but liquor and tobacco are ordered more. 
No trend or seasonality in monthly chart, but we can see a surge in purchases in July, August and December.
Similarly, in weekly chart there is a surge in purchases from Thursday to Saturday.

![dash29](https://user-images.githubusercontent.com/44000865/89683034-5dd4f700-d915-11ea-9818-4e6808cddec6.png)

# Certain items that can be taken off the menu
Our analysis shows that merchandise, wine and miscellaneous items are the least sold items. Many of them are sold only once in a year.
Few tobacco, food and beverage items are also sold only once in the entire year.
They can be taken off the menu.

![EDA_L 1](https://user-images.githubusercontent.com/44000865/89683425-231f8e80-d916-11ea-82e9-f02167baefef.PNG)
![EDA_L_2](https://user-images.githubusercontent.com/44000865/89683437-2a469c80-d916-11ea-9b97-d6d77b5689e5.PNG)
![EDA_L3](https://user-images.githubusercontent.com/44000865/89683454-30d51400-d916-11ea-9c78-e7f7cdc9b353.PNG)
![EDA_L5](https://user-images.githubusercontent.com/44000865/89683471-392d4f00-d916-11ea-890a-16f61c797fa4.PNG)
![EDA_L4](https://user-images.githubusercontent.com/44000865/89683498-45191100-d916-11ea-9087-02d91e10aa01.PNG)

# Analysis of the most commonly occurring sets of menu items

By applying Market Basket Analysis, we measure the strength of a rule(one product is associated to another) by calculating the following three metrics- support, confidence and lift.
Rules with a high support are likely to be applicable to a large number of future transactions.
The higher the confidence, the greater the return rates you can expect for a given rule.
Lift summarizes the strength of association between the products on the left and right side of the rule, the larger the lift the greater the link between the two products.
## 17 rules sorted by metric “Support”
These rules are sorted by the "support" metric. These items on the LHS, are the most popular items sold in the cafe and driver of traffic to the store. Nirvana hookah single(tobacco) is highest sold item and rule confirms that is sold with Red bull drink(beverage).  Tobacco with beverage, like SAMBUCA with red bull. 

![Picture17](https://user-images.githubusercontent.com/44000865/89683876-f61fab80-d916-11ea-9ce0-a3b6d0d6a3ce.png)

## 17 rules sorted by metric “Confidence”
These rules are sorted by the "confidence" metric. This metric helps in deciding best combo offers by showing the items that are bought together. These 1st two rules are having the same food items bought together. High confidence and high lift suggest these are the best combos. Support says they are not so popular items. 

![Picture27](https://user-images.githubusercontent.com/44000865/89683995-2cf5c180-d917-11ea-8e10-80d0e469b559.png)

## 17 rules sorted by metric “Lift”
Lift indicates  the strength of an association rule over the random  co-occurrence of item. A lift greater than 1 suggests that the presence of the antecedent increases the chances that the consequent will occur in a given transactions. Market basket analysts search for rules with lift that are greater than 1 backed with high confidence values and often, high support.

![Picture37](https://user-images.githubusercontent.com/44000865/89684067-5282cb00-d917-11ea-8848-0184484d0f2b.png)

## High confidence high support 
There are no significant rules, with both high support and confidence.
![scat](https://user-images.githubusercontent.com/44000865/89684391-f1a7c280-d917-11ea-9fff-dda09456795d.png)

![graph](https://user-images.githubusercontent.com/44000865/89684432-0ab07380-d918-11ea-9e54-de8cc8aaf1d0.png)

# All 17 Rules for finding popular combos 
![final](https://user-images.githubusercontent.com/44000865/89684523-421f2000-d918-11ea-8040-413fe99f8715.PNG)

# Popular combos for coffee shop

Food with beverage combos 
Beverage with tobacco combos 

1. LEMON INFUSED CHAR GRILLED VEG with ADD HERB ROAST CHICKEN
2. ADD HAZELNUT FLAVOUR with [ CAFFE LATTE / CAPPUCCINO ]
3. B.M.T. PANINI with [ FRENCH FRIES / ADD FRIES ]
4. MAGGI NDL ARRABIATA with [ SAMBUCA / B.M.T. PANINI ]
5. RED BULL ENERGY DRINK with [ NIRVANA HOOKAH SINGLE & QUA MINERAL WATER(500ML), or SAMBUCA ]
6. BLACK CURRANT ICED TEA with LEMON ICED TEA
7. ESPRESSO with CAPPUCCINO
8. BUN MASKA & CHAI with MASALA CHAI CUTTING















