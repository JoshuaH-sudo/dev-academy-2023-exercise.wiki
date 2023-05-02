This is a list of various challenges that I encountered when working through this assignment. They are separated by mainly front-end and back-end and further divided up as needed.

# Starting the project
It as at first a bit daunting to start the assignment, like with any project. I knew I had a lot of time to do this assignment but I did not know how long everything would take to implement, I wanted get a quick head start but I also wanted to ensure I met every requirement to a high standard and did not rush any component of the application. I did this by trying to just start with a simple skeleton of the application, A base that could be expanded upon. 

This was achieved by, setting up the file structure, sending the index.html file, ensuring that React and Typescript was working, etc. Once the outline of the ExpressJS app and the structure of the front-end was set, it was easy to have a clear understanding of the application flow and make changes later on, this also helped prevent any major refactoring from misunderstanding requirements or bad architecture.

# Learning jest
I surprising have had little exposure to using test frameworks, especially for unit testing. I have used [Selenium](https://www.selenium.dev/) with [Cucumber](https://cucumber.io/docs/guides/overview/) in the past to make end-to-end tests but I found those tools to become very clunky very quickly. 

Jest is always recommended when ever I look up testing suites for applications using React and has been a tool I wanted to learn for a long time. I was very impressed how easy it was to use once I understood what was exactly. I kept confusing the test runner with test libraries like `testing-library/react`, I had assumed that Jest somehow was meant to handle the rendering and checking of my components. I eventually learned what jest was and while though it is considered the standard for testing React applications, it can be used for any frameworks, like the back-end tests with Node / MongoDB environment.

Through this assignment I now know what it is and I understand more on how to use it appropriately to tests my code regardless of the framework or environment.

# Getting leaflet to work
Google maps api was my first choice to display the station map data but it took setting up an account and billing information. So instead, I used a library called, [Leaflet](https://leafletjs.com/) which uses Open Streets Map and with a wrapper, [React Leaflet](https://react-leaflet.js.org/) to make it easier to use.

The library worked great and was quick to get setup. However there were two main problem I encountered:
1. Import in the png assets to display the drop down pin.
2. Re-render the map when stations switch within the single station view.

The first problem was solved by updating my web-pack build script to [handle png file imports](https://github.com/JoshuaH-sudo/dev-academy-2023-exercise/blob/main/build/webpack/webpack.dev.js#L27) and place them within the public folder that was easy to access, as the leaflet library by default expected the images to be in /public not /public/dist like I had placed everything else in. I then updated the express routes to [serve the static files within the root of the /public folder](https://github.com/JoshuaH-sudo/dev-academy-2023-exercise/blob/main/src/server/index.ts#L32). 

This was a fun problem as it did not require a lot of code to solve but instead improvement to the overall build and bundling of the client code. Setting up things like environment is a aspect of web programming I find can be quite challenging as the code base is never really aware of what environment it is in.

The second problem was trying to get a library like Leaflet to work within a framework like React. Even with the React Leaflet wrapper, it had certain limitations due to its properties being [immutable by default](https://react-leaflet.js.org/docs/start-introduction/#component-properties), which made it hard to update the UI when things changed. So to workaround this, I set the [key of the Leaflet map component to the station id](https://github.com/JoshuaH-sudo/dev-academy-2023-exercise/blob/main/src/client/components/single_station_view/components/Station_map.tsx#L33), so when the station id changed this would cause the Leaflet map to re-render and updating the UI.

This was a strange solution, as most of the time you set the key value to something consistent to prevent unnecessary re-renders. However, this solution needed me to break what I would consider standard rules to achieve the result I required. This trick will definitely be added to my React toolbox the next time I need to force something to render.

# AWS ECS CI/CD deployment
I encountered and overcame many problems along the way in trying to use AWS with no previous knowledge. 

## Defining the task definitions and cloud formation. 
When I first started using AWS I tried manually creating containers and services on ECS. 
This was very challenging as I did not understand what all the various options meant and how to link the mongoDB container to the app container. Luckily, docker-compose has ECS integration and automated this process with the [convert](https://docs.docker.com/cloud/ecs-integration/) which helped me get started in deploying the application.

## Setting database credentials and storing secrets.
I originally made a error when I first started committing my cloud-formation changes, where I stored the credentials in the repo. I did not realize at first, that environment variables and normal docker secrets are stored in plain text within the template. I quickly reset the credentials used and edited the docker compose file to use AWS secrets, which were supported by docker, to pass in the variables safety. 

However for some reason, I could not set the root username and password for my mongoDB container. When I set the root credentials it would prevent the app container or the Mongo Compass tool from connecting. Here is a list of alternatives I tried to fix this issue. 

1. As secrets are stored in /run/secrets/secret_name as a text file, I tried setting the secrets to the supported MONGO_INIT_ROOT_(USERNAME/PASSWORD)_FILE environment variables but this did not work. I originally though that the AWS secrets were not being passed but this same method work to pass the MONGO_URI via the MONGO_URI_FILE environment variable to the app container. I confirmed that the variables were being passed as I tried setting the credentials during the GitHub action deployment workflow, it still did not work. So I knew the secrets were being passed.

2. I tried using a initdb script to the container to try and set the root credentials programmatically but I was not able to successfully pass the script in and could not determine as to why.

3. I tried avoiding setting the mongo container in the AWS cloud-formation and use [Mongo Atlas](https://www.mongodb.com/atlas) which would export the hassle of managing the database and the container. However, even though I allowed my cluster to accept any access IP. The app container in AWS was not able to connect, even though the same uri worked locally. Atlas does provided a [private connection endpoint](https://aws.amazon.com/blogs/apn/connecting-applications-securely-to-a-mongodb-atlas-data-plane-with-aws-privatelink/) to link a AWS service to it but this would have cost more than $30-$40 a month, for the purpose of the exercise I felt that it was not necessary.

In the end, the only thing I could do to provide some level of security was to not expose mongoDB's port (27017) which prevent direct access outside the ECS service network. This is not ideal but for the sake of time and because the application does not contain any sensitive data, I felt it best to leave it and focus on polishing the rest of the application.

# Separating development and deployment requirements.
While trying to make a feature rich project to demonstrate my skills and knowledge, I did go down a few rabbit holes that led to a waste of time and implementing features that were not necessary. As sometimes I did not separate the concerns or problems of development with the actually application requirements and the end result.

When I started this application I wanted to leave enough time to polish the application and not submit it in the last week. So once I had completed all the required and optional tasks for the assignment, I could focus on making cool new features and make my project stand out. However near the end of this project, I had spent a lot of time trying to get the ECS deployment trying to work and was running out of time. Most features and branches I worked on were necessary and had a purpose but the improvement to the CSV importing was not needed.

Throughout development on the project, I had to reset the test database multiple times and constantly importing the data again which was very inefficient in practice. So I felt that I should eventually make an improved solution to make it more efficient. But this was not really a requirement of the application once it is deployed, as the database is never edited through the application and does not require to be reset at any time during usage. There isn't really a case where importing a file may be stopped, only if the entire deployed application is teared down or stopped and built again. 

By going downing this rabbit hole, I ended up implementing more code than needed and I made a mistake of not developing it in a feature branch to make it easy to turn back, once I realized my mistake. This dropped my code coverage percentage, which I try to keep at %80 or more. So I then had to write more tests and placed extra stress myself as the deadline for the exercise approached.

This taught me to be patience with my work even when getting near the end of a project where the pressure, "to just be done with it", builds up. I was able to realize my mistake early enough to note continue down rabbit hole and allowed me to finalize my project.

# Duplicate code and logic
Later in the project I found that I was copying a fair bit of code between the station and journey controller, as a they both shared a very similar requirements like `get_config()` and `create_file_tracker()`. I kept most of it separated early in the project, as I felt that I would start to add more collection / controller specific logic similar to the pagination/query or CSV import methods which had different parsing requirements. 

Still the pagination logic and the file_tracking logic could have been consolidated to a singular module or class and pass in a parameter to define which collection to look at. This will lower the amount of tests I would need to write and make the code base more slim and easier to manage. 

If I had more time on the project, I would refactor the common controller functions and other parts of the code. It is important to make code modular and keep concerns separate but sometimes it is good to consolidate common functionality, once a point is reached where the requirements of an application become clearer and understood.