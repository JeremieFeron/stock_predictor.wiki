Welcome to the Centrale-Python-Tardy-Gupta-Feron wiki!

This project was submitted as a coursework for Mr.Teboul's Python Class at Centrale Supélec. 
The following describe how we came about building a stock_predictor app, what role each of us had and what we have learnt from this experience. 

1. A brief project description


2. How we got there 


3. Division of the work 
4. What’s next



#  3.      Division of the work 

Mathieu:
I have worked on the data extraction part. I have built a web scraper to extract the prices of a specific stock on the yahoo finance website. This data will be used to compute predictions. I have worked on both the BeautifulSoup package and Xpath. I find Xpath more intuitive to locate specific elements on a webpage. Unfortunately, it seems it is easy to block data request that uses Xpath. It was the case on the yahoo finance page. I therefore had to use BeautifulSoup to overpass this and be able to extract our data.

I also worked on another web scraper that extracted the list of elements in a table of a wikipedia page. This is used to obtain a list of tickers’ names. The goal is to have a list of tickers that a user could potentially choose to buy. Daily, we want to execute our prediction on all of the tickers. The user will then be given a recommendation on which stock to buy based on their stock price’s potential growth.

On the front end, I have learnt how to use certain bootstrap features including nav bar, tables and forms.

I am currently also working on the third functionality of the web site. The goal is to input several tickers name. We will then execute our convex optimisation algorithm to find the most efficient portfolio allocation. We want to minimise the risk of the user for a given return. I have worked on this along side Jérémie.

I have also managed to create a user registration function connected to an sqlite database. I have not added it to the file that we submitted. On its own, it does not add anything the project and it was mostly copy pastes on external sources. The aim was to give the possibility to users to save their personal portfolio and use it when needed on our third functionality. I am still working on this.


Jeremie : 

Personally, I first focused my work on building the website and dealing with Flask (creating pages ect...). Then I worked linking Mathieu’s scrape function and Avantika’s moving average function together). How to call them and pass them arguments, how to implement the POST method. 

	We then shared our work together and from there the project improved organically, each of us making small modifications. 

	In the end I worked on the overall structure of the project to make sure it fits python projects architecture standards. Some of the code needed to be broken down in different files.  For example I cleaned the Flask app, taking most of the code out of it and putting into tomorrows_price.py where we call each functions (instead of having the scrape function being called inside the moving_average one). Finally, I tried to make the code a bit more readable by using pycodestyle and wrote pydocs. 

I intend to continue working on the project after the holiday. Indeed, for me the initial aim of the project was to learn ML techniques which I haven’t had time to do due to other course work. I am very happy with what we have done, considering all of us started from scratch in python, now I would like to implement other predictions function and an actual stock trading strategy. 
 
