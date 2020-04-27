## Sprints documentation

### Sprint 1 (23rd - 27th March)
- We will have our sprint meeting weekly on Monday from 12-12:30pm.
- We decided to use Github Actions for Continuous Integration, since it already provides us integrated tools that we wish to use. i.e coveralls, sonar qube
- We decided to have data (mongodb server) in a separate docker image.
- Tasks for this sprint:

  a) Joey works on creating the docker and CI for mongodb server and also migrating the movies data from csv to mongodb.

  b) Rohit works on creating the docker and CI environment for flask server. He will also work on creating the necessary API calls and test it with the database.

  c) Timo works on creating the docker and CI environment for client and possibly also the react UI for movie card.

For the tasks, we will all coordinate on docker and CI environment.


### Sprint 2 (30th March - 5th April)
#### Previous Sprint Reflection

- Rohit worked on the server. Server repo now has Dockerize, Actions and coveralls configured.
- Timo worked on the client. Client repo now has Dockerize and Actions configure.
- Ming worked on mongodb and he wrote a script to convert csv data to mongodb. We can also now run mongo server inside docker.

#### Some Challenges we faced:
- understanding the flow of push and pull requests.

   **Solution**: We decided to use simplified gitflow from now. That is master would be used for release, develop would be the current branch reflecting latest changes and we would have separate feature branch for any new code and pull requests needs to be opened to get it merge to develop

- How to persist data inside the dockerized mongodb? We every new docker run or image, the data is lost and not persisted.

   **Solution**: We need to keep the data on localhost and point it to docker.

#### Tasks for this Sprint
- Ming works on setting up Docker and CI and persisting the movies data.
   
    **Deliverables** 
      
      a) configured Dockerfile 
      
      b) Configured actions.yml for CI 
      
      c) docker image with movies data

- Rohit works on docker-compose and configuring server to access mongodb 

    **Deliverables**

     a) docker-compose.yml

     b) a query that connects to mongodb docker and fetches a random movie data.

- Timo works on the client to implement basic UI components

    **Deliverables**

     a) main game board UI with some buttons and selectables

     b) UI for movie card (if time allows)

### Sprint 3 (6th April - 10th April)
#### Previous Sprint Reflection

- Rohit added docker compose and action configuration for automatically pushing the images to dockerhub.
- Timo worked on the UI of client 
- Ming worked on writing db queries to fetch movies information for cards and deck.

#### Some Challenges we faced:
- different ways to configure docker compose when using separate github repository was confusing. The suggested solutions were, organizing repository in a way that all of them lie in one root repo or having them as submodule.

- After understanding the docker compose, the solution to fetch other images from Dockerhub was used. The Docker compose now resides in client repo.

#### Tasks for this Sprint
- Ming works on setting up Docker and CI and persisting the movies data.
  
- Rohit works on docker-compose and configuring server to access mongodb 

- Timo works on the client to implement basic UI components


### Sprint 4 (20th April - 24th April)
#### Previous Sprint Reflection
- Docker compose has been added to the client repo

- Database has been set up

- Basic UI and game logic is done

#### Tasks for this Sprint
- Ming works on server queries.
  
- Rohit works on UI for game rules page

- Timo works on implementing the game logic

### Sprint 5 (27th April - 1st May)
### Previous Sprint Reflection
- Timo had problem connecting the mongodb database to server inside the docker containers.
- Ming completed the work on queries, the queries can now return movies data with random ordering
- Rohit worked on adding UI for rules page. He decided to make use of Materials UI for frontend

#### Tasks for this Sprint
- Ming works on unit testing
- Rohit works on UI and migrating the login UI to materials framework also fixing the issue with docker
- Timo works on updating the client application to make use of the data from mongodb and also updates some of the
game UI

### Sprint 6 (4th May - 8th May)
....
