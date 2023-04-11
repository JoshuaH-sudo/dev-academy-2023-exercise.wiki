This is a list of various challenges that I encountered when working through this assignment. They are separated by mainly front-end and back-end and further divided up as needed.

# Starting the project
It as at first a bit daunting to start the assignment, like with any project. I knew I had a lot of time to do this assignment but I did not know how long everything would take to implement, I wanted get a quick head start but I also wanted to ensure I met every requirement to a high standard and did not rush any component of the application. I did this by trying to just start with a simple skeleton of the application, A base that could be expanded upon. 

This was achieved by, setting up the file structure, sending the index.html file, ensuring that React and Typescript was working, etc. Once the outline of the ExpressJS app and the structure of the front-end was set, it was easy to have a clear understanding of the application flow and make changes later on, this also helped prevent any major refactoring from misunderstanding requirements or bad architecture.

# Learning Jest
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