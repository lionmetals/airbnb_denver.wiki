Welcome to the airbnb_denver wiki!

<h1>Ask:</h1> 
<b>Which Airbnb hosts would most likely need a cleaning service?</b>
<br>
City: Denver, CO

<h1>Prepare</h1>
Data: http://insideairbnb.com/get-the-data
<br>
Loading Data:
Load listings.csv and reviews.csv 
![Screenshot 2023-01-05 at 12 43 05 PM](https://user-images.githubusercontent.com/114360846/210876333-32f5648a-7139-4966-a7c4-ad1fb45153dc.png)


First did this, but seems like a lot of the listings aren’t active anymore


So made a new query where they have current listings: has_availability IS NOT FALSE 

Still gave me unavailable listings! Ahh!

Made number_of_reviews > 5 and this seemed to help




Dirty dirty: 

