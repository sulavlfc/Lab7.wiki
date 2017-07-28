For the first part,i created a twitter app and used my credentials in a Node.JS app.  I used node js twitter package and on "/trends" route, twitter apis "trends/place" is called where place is WOEID of a place. I've used place id as 23424977 for USA. The data returned from the api is parsed to check if the tweet_volume is not null as the result has trends number as 10 for many cases. The trends not having null value in tweets_volume are extracted and written in a csv file [inside public directory] and at the same time an ejs file containing the d3 script for bubble chart is loaded which takes the csv containing the trends data as input. 

For the second part, i passed a simple data containing the marks for subjects and displayed them on a bar and pie chart using nvd3 which is a visualization library on top of d3. 

_Note: Please do npm installl before running the code. The second part is in the **chart.html** file inside source folder and has no relation with the actual node project_
