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

## Technologies used, and why
* Python Flask for building the REST API (very efficient to expose REST APIs using an extremely lean syntax in Python). 
* ReactJS for designing the game UI (well-established stateful JS framework) 
* MongoDB as the database (document store, optimal for saving & querying semi-structured data)
* GitHub Actions as the continuous integration tool (extremely-well integrated into GitHub, is relatively new and we wanted to try it out)
* CodeCoverage, Coveralls as the code quality tools (TODO: add reason why we use it)
* Dockerfiles to specify Docker images for each of the three architecture parts (can be configured efficiently, when basing images on popular, existing ones)
* Docker compose to connect all three parts on DockerHub (easy-to use when it comes to let Docker-ized microservices interoperate with eachother)

## API Description
The frontend would need to query the API to get information about cards, so the API calls that we would need are
* get_card_information (params)
* get_randomized_deck (params)


## REST API Specification
* fetch movie card information <br />
  * Path and method <br />
   `/game/<int:game_num>`
   `methods=['GET']`
  
  * keys of the returned document <br />
  `['rating', 'poster_path', 'revenue', 'popularity', 'budget', 'title', 'runtime']`
  * number of returned objects <br />
  `20 (10 cards for each player) for one round`


## Additional Desired Features
* Actor and Director card and deck
* Randomized deck, that contains a mix of actor, director and movie cards
* Hint option i.e letting human player know some characteristic of computer card so he can make a better move.

## Sprints documentation
The weekly sprint meeting discussion can be found [here](https://github.com/kaushik-rohit/top-trumps-server/wiki/Sprint-Documentation)

## Microservices
* All three repositories feature a Dockerfile, which gets triggered upon merging pull requests into the develop or master branch and can be used to build Docker images on which the microservices will eventually base on.
* Using GitHub Actions in the respective repositories, the images for the server as well as for the database part are built upon commits being pushed to the develop branch and uploaded to DockerHub.
* With a docker-compose.yml file in the client's repository, we let the three microservices parts interact with each other, by retrieving the images for the server and the database part from DockerHub.
* To scale the application, it would be possible to do so by scaling all three microservices (client, server, database) using e.g. a Docker Swarm, in which the number of running containers per service can be dynamically scaled and thus, the workload be balanced. Scaling is possible for all of the three microservices, as the application is state-less, meaning that since the application neither writes onto the server nor onto the database, we could scale the number of autonomously running containers without running into consistency issues.

## Agile strategy (Kanban)
During the project, we loosely followed a Kanban strategy. More specifically, we organized work in weekly sprints and planned and tracked progress using Kanban boards. Lists of kept up-to-date Kanban boards can be found on the respective repositories under tab _Projects_.


## Code
- [client](https://github.com/mingYi-ch/top-trumps-client)

- [server](https://github.com/kaushik-rohit/top-trumps-server)

- [database](https://github.com/mingYi-ch/top-trumps-mongoDB)