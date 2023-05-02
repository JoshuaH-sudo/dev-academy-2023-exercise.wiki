This is a list of explanations and commentary about the reasoning behind my implementation decisions.

# Architecture
I choose to do a Single Page Application (SPA) as I felt that the usage flow was not complicated enough that the application need to be broken up into pages or that there was a requirement to bookmark a position somewhere in the flow. 

I felt that making things into modular components or views was better because, there was only one main piece of information displayed at any time, the journeys table or station table. Another benefit is the single station view, having the station's details be displayed in a modal allowed for easy transition between the stations list in the table and the details of each station. This quick transition within different sections of the app has a more responsive feel to user interaction, instead of the whole page loading in on every switch, only a small sections where data is being displayed requires some loading state. This could have still been achieved with tools like Remix or React Router.

I did consider using [Remix](https://remix.run/) to create client side routing as each view (Journey, Station and Single Station) needed to make a request to the back-end on mount. Having a client router would have help streamlined this process but I felt it wasn't necessary, as there was no complex navigation or sever-side rendering of components and it would not enhanced the app all that much. 

# CSV Data Handling
I was worried that if the HSL site was down or whoever clone my assignment, might not have access to the dataset which would prevent them from running the app. So I choose to compress the data in a tar ball to help ensure that during demonstration of this assignment, the data will always be available to use.

# Tech stack
I choose to use a standard tech stack for this web application, as it is what I am most experienced in and what I believed would handle the problem the best. 

## [Node.js](https://nodejs.org/en) / [Express](https://expressjs.com/)
Made it easy to separate the code from creating the route, setting up the MongoDB collections and creating the logic to handle the request. I am a very functional and organized kind of programmer, so having the code sorted into their own sections, allows me to read it more easily and ensure that each main function only handles a specific task/problem.

## [MongoDB](https://www.mongodb.com/) / [Mongoose](https://mongoosejs.com)
Was chosen because this application did not have any major relationships between different sets of data. While though journeys contained station ids, that was the only major relationship any data had. With station statistics, I could have maybe created a station stats collection / table, created while importing the CSV data, but I felt that this would be hard to maintain and keep up-to-date with changes to the journeys collection.

Mongoose / MongoDB already provided fairly simple methods that could sort through the journeys collection and filter it against a specific station and by getting things like the station stats at runtime, ensured that the statistics had the most recent journey data to work with. Even with thousands of journey documents, the speed of the application was fairly quick in getting the station statistics.

## [React](https://react.dev/) and [Emotion](https://emotion.sh/docs/introduction)
React is amazing to work with and is a big favorite of mine, I have a small amount of experience with other frameworks like Angular but I found React has a smaller learning curve. I also like that the logic and styling / presentation are kept in the same file. While though I like to keep aspects of logic in my code separated, the presentation of data and the handling of it are very dependent of each other, like sorting table items or applying a on-click handler, how the data is transformed will dictate how it is presented and vise-versa. It is also the framework required to use [Elastic's UI libary](https://eui.elastic.co/#/).

## [AWS ECS](https://aws.amazon.com/ecs/)
I have had small experiences with AWS and its tools but I have never tried it out in a project, so I took it as a good learning opportunity. The biggest advantage to AWS ECS, is that docker has [ECS integration support](https://docs.docker.com/cloud/ecs-integration/) to automate the process of deploying docker compose files to ECS. Docker compose has the `convert` / `config` feature that automatically parses the `docker-compose.yml` to the cloud-formation template. There is also a GitHub Action plugins, that can allow me to update the template during the workflow execution to use the latest pushed docker image, which was apart of the same workflow.

## [Elastic UI (EUI)](https://eui.elastic.co/#/)
This is a UI library that I love to use, as it can make an app look beautiful with minimal effort. It has a lot of fun features in its framework like tutorial guides, tables and forms. This suites the requirements of the assignment perfectly and allowed me to focus more on the core application without worrying about table functions like sort and pagination, modals and many more.

## [Typescript](https://www.typescriptlang.org/)
The benefits of using typescript are very well known but I enjoy using it as it helps find bugs within my code very quickly and also allows me to think more about what I expect my data structures to be and help ensure that I provide the write kind of checks to ensure they meet that structure. It is a tool I use everyday at work and in my own personal projects and I enjoy using it and ensuring all my code is as typed as possible.

## [Jest](https://jestjs.io/) and [Supertest](https://www.npmjs.com/package/supertest)
Jest is always the tool recommended when searching for ways to test React applications. It contains all the functionality of other testing stacks like mocha, chai and sinion into one package, making it easy and consistent to tests all aspects of my code. Especially with back-end testing, where I needed to spy on functions to make them fail on purpose or mocking data. Using [Supertest](https://www.npmjs.com/package/supertest) helped make it easier to mock requests to test the routes and api of the application.

## [Docker](https://www.docker.com/)
I used Docker for a few reasons: 
- My main machine uses windows but most of my development occurs through [WSL](https://learn.microsoft.com/en-us/windows/wsl/about) so it can be challenging to ensure consistent behavior between development and running my application. 
- It is a bit difficult to setup mongoDB on WSL, so using a container will help ensure a consistent environment for the database.
- I planned early on to put my application on the web so having the whole application run in a container will make it capable to run on any host provider I use.

## [Yarn](https://yarnpkg.com/)
I do not have a particular preference for any package manager but Elastic UI package only supports yarn, so I decided to use that to ensure that all packages are installed correctly.

## [Github Actions](https://docs.github.com/en/actions)
I wanted to expand and show off my devOp skills and learn more about automating important tasks within my code such as testing or pushing my application to the web on every major feature. This also helped me display important information like code coverage, which gives a nice polish to my application's repo and conveys important information about the code base.

## [Figma](https://www.figma.com/)
I am a visual learner and having diagrams help a lot in getting started in a project, as I can break down tasks in my mind by working with something physical first and then adding the functionality to it later. I don't have any professional experience in UI/UX design or Figma, but I do a lot of art in my spare time and I enjoy making my applications look good. So I wanted to start learning a new tool to make it easier to plan out a project but to also be able to demonstrate a implementation or component to my colleagues before I go to build it, which can help prevent hard refactors later on. EUI also provides Figma components to use, which makes it easy to start with.