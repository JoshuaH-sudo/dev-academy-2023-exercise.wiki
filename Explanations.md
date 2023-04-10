## Introduction
This is a list of explanations and commentary about the reasoning behind my implementation decisions.

## App Overall
### Tech stack
I choose to use a standard tech stack for this web application, as it is what I am most experienced in and what I believed would handle the problem the best. 

#### NodeJS / ExpressJS
Made it easy to separate the code from creating the route, setting up the MongoDB collections and creating the logic to handle the request. I am a very functional and organized kind of programmer, so having the code sorted into their own sections, allows me to read it more easily and ensure that each main function only handles a specific task/problem.

#### MongoDB / Mongoose 
Was chosen because this application did not have any major relationships between different sets of data. While though journeys contained station ids, that was the only major relationship any data had. With station statistics, I could have maybe created a station stats collection / table, created while importing the CSV data, but I felt that this would be hard to maintain and keep up-to-date with changes to the journeys collection.

Mongoose / MongoDB already provided fairly simple methods that could sort through the journeys collection and filter it against a specific station and by getting things like the station stats at runtime, ensured that the statistics had the most recent journey data to work with. Even with thousands of journey documents, the speed of the application was fairly quick in getting the station statistics.