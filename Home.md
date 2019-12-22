Welcome to our wiki!
Contributors: Mathieu Tardy ; Avantika Gupta ; Jeremie Feron

This project was submitted as a coursework for Mr.Teboul's Python Class at Centrale Supélec. 
The following describe how we came about building a stock_predictor app, what role each of us had and what we have learnt from this experience. 

1. A brief project description
2. How we got there 
3. Division of the work 
4. What's next



#  1.      A brief description of the project


We built a web-based stock prediction app. In short, it allows user to enter a traded company’s name and get a prediction for tomorrows’ stock closing price. 
	The app has three core components: 
-	The scrape function, built from BeautiffulSoup, it takes company name (or ticker) the user entered, retrieves the financial information about the company’s stock price for the last year on yahoo finance and transforms it into a data frame.
-	The prediction algorithms (for now mainly moving average): run on the outputted dataframe from the scrape function and gives a prediction for tomorrows closing price. 
-	The Flask app, Links the functions together, allows to call them, pass them arguments through a POST method and display their results via html web pages. 


# 2.       How we got there 

  As many python beginners we started this project with very different idea from what we did in the end. Initially, we wanted so scrape booking websites (such as Tripadvisor) to enable users to optimize their journey depending on what they liked, wanted to do and where they wanted to go. At some point we realized this was too ambitious and constraining.
  We therefore scaled down and started focusing on finance. Keeping the idea of scraping website we thought this project could be an opportunity to dive deep into machine learning algorithms. Here as well, we had to scale done one more time as before working on complex model we needed a project structure and some basic functionalities that worked. 
  This is how we came about building this webapp. It was very practical as we could divide the work in three and each of us got familiar with a different Python package (Flask, bs4, numpy…). Dividing the work into more simple models also enabled us to be more motivated, as one was making progress it pushed the other to produce something as we all needed everyone’s input for the project to work. 
  Scaling down was really the best decision we took and the route that led us to that decision taught us a lot about project development. The app now works from A to Z fully in Python and that is where the true value of the project resides so far. Indeed, the maths we use for predicting prices are basic but having got this far will now enable us to add more to it. We have a solid base from which we can work to gradually step up this project with the final goal to implement a real-life trading strategy from it.   


#  3.      Division of the work 

Mathieu:
I have worked on the data extraction part. I have built a web scraper to extract the prices of a specific stock on the yahoo finance website. This data will be used to compute predictions. I have worked on both the BeautifulSoup package and Xpath. I find Xpath more intuitive to locate specific elements on a webpage. Unfortunately, it seems it is easy to block data request that uses Xpath. It was the case on the yahoo finance page. I therefore had to use BeautifulSoup to overpass this and be able to extract our data.

I also worked on another web scraper that extracted the list of elements in a table of a wikipedia page. This is used to obtain a list of tickers’ names. The goal is to have a list of tickers that a user could potentially choose to buy. Daily, we want to execute our prediction on all of the tickers. The user will then be given a recommendation on which stock to buy based on their stock price’s potential growth.

On the front end, I have learnt how to use certain bootstrap features including nav bar, tables and forms.

I am currently also working on the third functionality of the web site. The goal is to input several tickers name. We will then execute our convex optimisation algorithm to find the most efficient portfolio allocation. We want to minimise the risk of the user for a given return. I have worked on this along side Jérémie.

I have also managed to create a user registration function connected to an sqlite database. I have not added it to the file that we submitted. On its own, it does not add anything the project and it was mostly copy pastes on external sources. The aim was to give the possibility to users to save their personal portfolio and use it when needed on our third functionality. I am still working on this.


Jeremie : 

Personally, I first focused my work on building the website and dealing with Flask (creating pages ect...). Then I worked linking Mathieu’s scrape function and Avantika’s moving average function together). How to call them and pass them arguments, how to implement the POST method. We then shared our work together and from there the project improved organically, each of us making small modifications. 
       
      In the end I worked on the overall structure of the project to make sure it fits python projects architecture standards. Some of the code needed to be broken down in different files.  For example I cleaned the Flask app, taking most of the code out of it and putting into tomorrows_price.py where we call each functions (instead of having the scrape function being called inside the moving_average one). Finally, I tried to make the code a bit more readable by using pycodestyle and wrote pydocs. 

     I intend to continue working on the project after the holiday. Indeed, for me the initial aim of the project was to learn ML techniques which I haven’t had time to do due to other course work. I am very happy with what we have done, considering all of us started from scratch in python, now I would like to implement other predictions function and an actual stock trading strategy. 
 

Avantika:

  This was my first proper introduction to Python. Considering that and the fact that this semester was extremely intense, I am extremely happy with the output. 

  I worked on coding the various functions to predict the prices like moving averages, weighted average and also the deviance from the actual prices. I tried to understand how these formulae work and code them myself, without relying much on inbuilt functions. 

  Like Jeremie said, one of the main reasons we chose this topic was to set foot in the world of Machine Learning. I also learned a lot from Mathieu & Jeremie about scraping and building the front-end, and am glad to have worked with teammates that constantly strived to improve the project. 

We do intend to work on this further and add functionalities to it, and also make it more user-friendly. 


#  4.      What's next

As you will notice if you look into the files of the project some of the functions we created are not displayed / used on the website yet. Of the 3 options you have on the landing page, only the first one is 'finished'
 - The comparator_prediction Makes stock price prediction on 1-500 firms of the S&P500 firms. But so far the 
   prediction is only the mean of the previous stock prices. We are working to improve it.
 - Some of the function in the mooving_average.py are inactive. 
 - The optimization file is also not connected to the website yet, it contains a portfolio_allocation function. 
   If given a list of tickers, the function can returns the best portfolio allocation to choose in order to 
   minimize overall variance for a specific epxpected return. 

Thank you if you red until there. Hopefully this text gave you an idea of how we worked on the project and where it is heading !