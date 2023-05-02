See the live version of application, deployed on AWS ECS [here](http://hsl-b-loadb-11qff09munsyd-65616a73f46464ed.elb.ap-southeast-2.amazonaws.com:8080/)
## Setup
### Prerequisites: 
Have yarn and docker installed on your machine.
This application was designed to mainly be run on a linux, WSL or equivalent OS/System

### Run locally from repo
- Clone repo
- Have a instance of mongo running.
- Install dependencies: `yarn install`
- Build app:
  - Development version run `yarn dev_build`
  - Production version run `yarn prod_build`
- Run `MONGO_URI=<mongo_uri> PORT=8080 yarn start`
- Open browser [here](http://localhost:8080/)

**Note:** Example mongo_uri: `mongodb://localhost:27017/hsl_bike_app`

### Run docker stack from repo
- Clone repo
- Run either (will setup mongo database and run the app):
  - The development version: `yarn docker_dev`
  - The production version: `yarn docker_prod`
  - The full release version on ECS: `yarn docker_release` 
- Open browser [here](http://localhost:8080/)

**Note:** To run the production version, you must set the variables in the `environment/` folder, which will be used as secrets in the stack.
Make sure to remove the, `TEMPLATE.`, prefix from the file name.

**Example mongo_uri:** `<db_username>:<db_password>@app_database/`

### Run tests
- Run all tests: `yarn test`
- Run frontend tests: `yarn frontend_test`
- Run backend tests: `yarn frontend_test`
  
*Please note: that there are current problems with mongoDB's support for Ubuntu 22.04 so backend tests may not be runnable see issue [here](https://github.com/nodkz/mongodb-memory-server/issues/732) and [here](https://github.com/shelfio/jest-mongodb/issues/351)*

### Docker image
```
docker pull joshuahsudo/hsl_bike_app:latest
```

# Using App
## Journal View
### Search and filtering
![search_and_filter_demo](https://user-images.githubusercontent.com/82687433/231115918-068c1bdb-5f15-4def-9afb-e82fef0eb23e.gif)

### Pagination and sorting
![sorting_and_pagination_demo](https://user-images.githubusercontent.com/82687433/231116132-d3ea3fc4-3fe9-4228-aeb3-ebdb08bc53a5.gif)

## Station View
### Table Actions (Same as Journal view)
![station_table_demo](https://user-images.githubusercontent.com/82687433/231117724-46ae0d86-ebd9-4972-8b4b-cda0ad8c114f.gif)

## Single Station View
### Open Single Station
![open_single_station_demo](https://user-images.githubusercontent.com/82687433/231119145-1fce8dbb-669b-48db-94f7-591e3ea31c9d.gif)

### Filter Statistic By Month
![filter_month_demo](https://user-images.githubusercontent.com/82687433/231119315-8b904b04-b0f1-4c6a-bf22-9b72bcbd251e.gif)

### Switch between stations
![station_switch_demo](https://user-images.githubusercontent.com/82687433/231120154-e2fae42c-0d3f-418b-986c-397adb12ea2a.gif)
