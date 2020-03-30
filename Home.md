# Top Trumps: Movies, a React based Web game

Our project idea is to build a react based web version of a popular cards game. The rules of the game are listed below:
* There are two players. For our basic version of the game, we will have one user player and other computer player.
* There can be multiple round to the game. We decide to keep the round limited to 10.
* In every round, both player gets assigned a card randomly from the deck.
* Deck is just a random sample of cards generated from our Movies dataset. For every game, we will sample 52 (or X) cards from the dataset for a given year.
* Every card includes the movie poster, a small description of movie and some feature of the movie like revenue, budget, year of release, number of languages, ratings
* Each user alternatively takes turn and select one feature to compete on.
* If the feature selected by user has a better value than his/her opponent, the user wins the round and gains point.
* The player with highest point at the end of 10 rounds wins the game.

## Technologies to be used
* Python flask for building the REST API
* React for designing the game UI ([github.com/mingYi-ch/ASE_Client](https://github.com/mingYi-ch/ASE_Client))
* MongoDB as the database
* Github Actions as the continuous integration tool
* CodeCoverage, Coveralls as the code quality tools

## API Description
The frontend would need to query the API to get information about cards, so the API calls that we would need are
* get_card_information (params)
* get_randomized_deck (params)

The backend side would need 2 classes:
* Movie Card
* Movie Deck

The information from both these classed would be passed as a json object, so we would need to_json method.

## Additional Desired Features
* Actor and Director card and deck
* Randomized deck, that contains a mix of actor, director and movie cards
* Hint option i.e letting human player know some characteristic of computer card so he can make a better move.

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