Welcome to the fanatic-client wiki!

MovieFanatic is a dynamic website with an intuitive user interface that allows both guests and logged in members to the website to view a featured movie, the most popular movies, best reviewed movies of the year, comedies and dramas all on the home page. When a movie is selected, the user is brought to the movie view, where everything from the director, producers, and cast to the tag line, imdb and rotten tomatoes scores, plot summary and more is available to see. Click on a director, actor or producer in the movie view, and you are taken to a different view, where you can see an actor or director’s profile image, birthdate, popularity, and biography. Below there is also a display showing the movies that the actor or director has appeared in. Throughout the application, there is a search bar near the top of the page where users can search for any movie by title, as well as actors and directors by name. Once logged in, additional features are available to the user such as rating a movie, adding a movie to a favorite list and adding reviews for each movie.

# Components
## Actor view
Component for the movie actors. Include bios and movies that actors were featured in.
## Comedic Movies
Component for movies that fall under as a comedy.
## Dramatic Movies
Component for movies that fall under as a drama.
## Edit Profile
Component that allows a user to edit their profile.
## Favorite Movies
Component that lists a user's favorite movies.
## Featured Movies
## Header
Component the creates the universal header for the web application.
## Main View
Component for the home page of the web application.
## Movie Review
Component that allows a user to submit a review for a movie.
## Popular Movies
Component that lists movies that are currently popular.
## Profile View
Component that allows a user to create an account and log in.
## Search View
Component that allows a user to search for a movie or actor.
## User View
## Year Movies

***

# Models
## OMDBAPI
Model that connects to a movie database API.
## actor
Model that represents the actor
## castAPI
Model that represents that cast of a movie
## configAPI
## creditsAPI
## crewAPI
## favorite
Model that represents a user's favorite movies
## movieAPI
Model that represents a movie
## ratingsAPI
Model that represents the ratings of a movie.
## review
Model that represents the movie's review
## reviewBean
## reviewCount
## user model
## user
Model that represents a user


***

# Services
## actor api
Service that allows functionality of the actor component
## color
## login
Service that allows functionality of the login component
## movie api
Service that allows functionality of the movie component
## review api
Service that allows the functionality of the review component
## user 
Service that allows the functionality of the user component