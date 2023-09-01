# adamjkeith HR_Tracking_WebApplication Wiki
 ## Information
This web application was developed to track Rosters, flights and a general HR board for the HR department of a company.

The web application is developed in languages:
- HTML
- CSS
- PHP
- HackLang
- JS

This application was developed with user interaction in mind, everything in the app is created to be familiar to use and easy to understand.

## History of development
This application was developed piece by piece, it started off with looking at animations in CSS and HTML which I was not very familiar with. 
Inspired by a computer game, I was testing filling up a coin pile with colour but it went wrong and made an animation where the coins grew from nothing and then fell on top of the grayscale coins, I added a loading bar and changed the coins to a company logo. This made a good loading screen so I decided to add an image which was just text to appear after the loading bar filled up and then to fade out to reveal a different page.

### Flight Tracker
After being given a task I decided to incorporate my loading screens as the basis for the web app. The first section I made was the flight tracker, I had to develop a way to store and retrieve data from a database, after lots of thinking I decided to store flight data in a long text format with spaces between the dates, this allowed as many dates as required to be stored in a single table column. Once data was retrieved from the database it could be manipulated to show the user flight information in any format. I needed to use cookies to store information for the user to get quickly, I had never used cookies before so this was a big learning curve.

After creating an overview I had to create an input page which was user friendly:
![image](https://github.com/adamjkeith/HR_Tracking_WebApplication/assets/57180415/3de623c7-2042-45d9-90f5-d8a1d0faee52)
The input page used multiple JS libraries to ensure it remained simple and familiar to the user.

Searching for flights meant I had to use a mix of cookies and JS and PHP to get data from the user to query the database to get data and then manipulate it to be easy to understand for the user:
![image](https://github.com/adamjkeith/HR_Tracking_WebApplication/assets/57180415/9c097752-79e2-4e5d-80ec-54587fcd4987)
Editing flights uses the same method but allows the user to click the info and change it before uploading it back to the database.

### Login Page
Creating the login page was my next step, I created a simple form and then stored info in cookies, this was used in the loading screen with AJAX (something I had not used before) to query the database and store useful info in cookies.
![image](https://github.com/adamjkeith/HR_Tracking_WebApplication/assets/57180415/4fb7b670-da5e-4fda-96df-be13597d0361)

### Settings
If there is a login page it means that employees should be able to change their password, so I worked on this next.
![image](https://github.com/adamjkeith/HR_Tracking_WebApplication/assets/57180415/808614bf-43b6-4b3b-8081-c67bee94585c)
To access settings it is good to use a recognizable icon, so I used a cog.
![image](https://github.com/adamjkeith/HR_Tracking_WebApplication/assets/57180415/53ea3e38-9875-46b2-b614-9363f86c0f9c)

### Roster
Creating the roster timetable required a new way of storing data, I ended up creating a layout of data which can be stored the same way as the flights (split with a space).

![image](https://github.com/adamjkeith/HR_Tracking_WebApplication/assets/57180415/9ab943c7-36d3-40d5-9db9-c810fe5108a8)



