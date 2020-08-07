Welcome to the Marketing Analytics wiki!

Here we will go though an detailed analysis of a cafe coffee shop purchases and suggest some combo offers by using Market Basket Analysis. 

Problem description: 
The owner of the restaurant wants to use his **point of sale data** to come up with a set of recommendations that can help his Café Chain increase his revenues.We do not have the customer level data here. 

Lets know the data we have from data dictionary. 








# ### Exploratory analysis for point of sale data - 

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











