# Story map

![F20Storymap](https://eecs441.eecs.umich.edu/img/F20/iosdevs_Storymap.png)
![W20Storymap](https://eecs441.eecs.umich.edu/img/template/Storymap.png)

## Integration with Streaming Services
Our app interfaces with the Spotify API, therefore it has access to Spotify's vast library of music. This allows us to get the title, artist, album cover, and Spotify link for almost any song, which can then be embedded into our UI.

[Code to translate a track-ID into its corresponding song info. using the Spotify API.](https://github.com/UM-EECS-441/musicsharingnetwork/blob/99fc65f00af7a71fb93cde5d44552d74e87f9801/frontend/music-sharing-network/SpotifyWebAPI.swift#L137)

## Sentiment Analysis
The core of our app is that it gives you music recommendations based on user sentiment towards songs. In order to do this, whenever a user makes a post and commentates on a song or comments on a post, we must feed this data into our recommender system so that it can grow and adapt.

[Code that sends a new post to our backend to be fed into the recommendation algorithm.](https://github.com/UM-EECS-441/musicsharingnetwork/blob/741c6cbba80b8d207eaf1c38a0dcdf907c547752/frontend/music-sharing-network/NewPostVC.swift#L55)

[Code that sends a new comment to our backend to be fed into the recommendation algorithm.](https://github.com/UM-EECS-441/musicsharingnetwork/blob/741c6cbba80b8d207eaf1c38a0dcdf907c547752/frontend/music-sharing-network/NewCommentVC.swift#L61)

When a user makes a post, the sentiment analysis algorithm runs on the text of the post and returns a boolean (True for positive sentiment and False for negative sentiment) and a score (from 0 to 1 indicating the strength of the sentiment), and from that data we get a score from -1 (most negative) to 1 (most positive) that represents a users sentiment towards the song they posted about. To run the sentiment analysis algorithm, `get_sentiment()` which is described [here](https://github.com/UM-EECS-441/musicsharingnetwork/wiki/Backend-Architecture#integrating-the-model-to-run-on-all-posts-made-by-users) is called, and then we get the score between -1 and 1 after that call [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L34-L35).

[More . . .](https://github.com/UM-EECS-441/musicsharingnetwork/wiki/Backend-Architecture#sentiment-analysis-model)

## Music Recommendations
The explore page displays our recommender system's recommendations based on three groupings: "artist-based recommendations," "genre-based recommendations," and "attribute-based recommendations." In order to do this, our frontend makes a call to the backend, which in turn makes three function calls, one for each recommendation grouping.

[Code that calls the recommendations REST API endpoint.](https://github.com/UM-EECS-441/musicsharingnetwork/blob/741c6cbba80b8d207eaf1c38a0dcdf907c547752/frontend/music-sharing-network/ExploreVC.swift#L43)

[Code, on the backend, of three subsequent function calls, one for each type of recommendation.](https://github.com/UM-EECS-441/musicsharingnetwork/blob/741c6cbba80b8d207eaf1c38a0dcdf907c547752/backend/routes/recommendations.py#L32)

There are two parts of our recommendation system
1. Music Taste Recommendations [(wiki)](https://github.com/UM-EECS-441/musicsharingnetwork/wiki/Backend-Architecture#get-recommendations)
2. Sentiment Analysis [(wiki)](https://github.com/UM-EECS-441/musicsharingnetwork/wiki/Backend-Architecture#sentiment-analysis-model)

Here, I will explain how the system works, starting from when a user posts a song, and then detailing how recommendations are made.

After a post is made, `update_attributes()` is called to update the user vector containing their preferences [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L41). 

### update_attributes(username, track_id, score) [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L145)

The function `update_attributes()`  takes in as parameters the username, the track_id of the posted song, and the sentiment score (between -1 and 1) for a post. 

After this, the function gets the user's feature vector (containing their preferences based on [these](https://github.com/UM-EECS-441/musicsharingnetwork/wiki/Backend-Architecture#spotify-audio-features) audio features of a song), their genre vector (containing their five most preferred genres), and their artist vector (containing their five most preferred artists) [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L148-L152). 

Then, using the posted track, it queries the Spotify API to get the audio features, artist ids, and genres for the track [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L155-L164). 

The audio features vector of a user consists of arrays for each audio feature, and each array consists of buckets that represent values that the audio feature could have. The next thing the function does is update these buckets based on the posted song. The value of an audio feature of a song is placed into a bucket by rounding its value to the nearest bucket [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L184). For example, if the instrumentalness of a song is 0.49, the value would fall into the '0.5' bucket. This bucket would then be updated by adding the sentiment score of the posted song to the current value of the bucket . The function loops through the features of the song and updates the all of the corresponding buckets for each feature in the user's audio feature vector [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L166-169). 

The genre and artist vectors for a user consist of artist and genres of songs that a user posted about. Each genre or artist has its own bucket, and the sentiment score of a post is added to the buckets for each artist and genre that the artist is associated with (the songs did not have genre tags with them, so instead we used the genre of an artist, which represents which genre most of that artist's songs fall under) [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L171-L177).  

Lastly, the function updates the user's audio feature vector, artist vector, and genre vector in the database [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/posts.py#L179-L181).

### get_recommendations() [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L11)

When a user goes to the explore page, they are given recommendations based on their favorite song audio features, artists, and genres. The function that generates the recommendations is `get_recommendations()`. If a user is not logged in, the explore page will show the top 25 songs in the United States [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L23-L25). 

If a user is logged in, the function will first get recommendations based on only a user's favorite audio features of songs. It uses the user's audio feature vector to determine which attributes of songs to query Spotify for. We build a keyword arguments dictionary [here](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L64). Then, we pass this dictionary into the Spotify API [here](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L33), and Spotify returns a list of songs with the audio features specified in the keyword arguments dictionary [(Spotify wiki)](https://github.com/UM-EECS-441/musicsharingnetwork/wiki/Backend-Architecture#spotify-recommendation-seed). In order to give the user interesting recommendations (not just songs that are the exact same as the ones they post about), we randomly select one of the top two buckets for each audio feature in the user's vector and use those bucket values as targets, so that the songs that are recommended have audio feature values very similar to the target values [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L72). This way, users may get songs with some of the audio features matching their most preferred value for a feature, and other features representing their second most preferred value. For example, if a user prefers really high tempo songs and really low tempo songs, sometimes they may get recommended high tempo songs, and other times they may get recommended low tempo songs. 

Next, the function gets recommendations based on a user's favorite artists and genres along with their favorite audio features [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L36-L50). The `get_personalized_genres()` and `get_personalized_artists()` functions retrieve the user's top 5 favorite genres and artists, which are then used along with the user's audio feature vector to query the Spotify API for songs with similar artists, audio features, and genres. [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L108-L128). There are two separate calls to the Spotify API, one to get similar genres and audio features as the user's favorites [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L39), and another with the user's favorite artists and audio features [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/routes/recommendations.py#L47).

# Engine architecture:

![Overview](https://eecs441.eecs.umich.edu/img/template/Overview.png)

Our backend server is written in Python using the Flask framework. The server is responsible for handling persistent storage/updates of data as well as running our analysis and recommendation algorithms. The server is containerized as a Docker application and deployed to Google Cloud Run for hosting. 

We use Google Firestore for persistent data storage. Firestore is a NoSQL serverless document database that offers a high level of flexibility in terms of schemas and scaling. Our backend server interacts with Firestore using the Firestore Python SDK. 

![Backend](https://user-images.githubusercontent.com/33809777/100775901-e0f0f000-33d1-11eb-9fb3-d77d775db634.png)

For more information on the services we utilize, see the following links:
* [Flask](https://flask.palletsprojects.com/en/1.1.x/)
* [Docker](https://docs.docker.com/)
* [Google Cloud Run](https://cloud.google.com/run#section-5)
* [Google Firestore](https://firebase.google.com/docs/firestore)

## Sentiment Analysis Model

We wanted to create a model that could classify posts about songs as either positive or negative. To do this, we first needed to obtain training data. We found a dataset of album reviews posted to Amazon. The README for this dataset can be found [here](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/mard_README.txt#L1). The training file is too large to be stored on our repository, so it can be found in our Google Drive folder [here](https://drive.google.com/file/d/1zv99l2mWo4EOOJ1pV6-Bh9_BmdLtqlFq/view?usp=sharing). 

The development process consisted of 5 steps: 
1. Cleaning data and splitting data to training and testing files
2. Getting the full list of vocabulary words found in the training data
3. Embedding reviews as feature vectors
4. Training and saving the model
5. Integrating the model to run on all posts made by users

#### Cleaning Data and Splitting Data to Training and Testing Files
The first step in developing our model was to clean the data and separate it into training and testing files.
The function `split_reviews()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/split_data.py#L7) accomplishes the following:
* Reads the raw data file
* Removes all unnecessary HTML strings [(List found here)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/split_data.py#L14)
* Removes all punctuation from the reviews
* Converts all words to lowercase
* Writes the review and label to training and testing files
  * label is 1 (positive) for reviews given 4 or 5 stars, -1 (negative) for reviews given 1 or 2 stars
  * Reviews with 3 stars were not included to avoid ambiguity in our model

#### Getting the Full List of Vocab Words Found in the Training Data
In order to embed reviews as feature vectors, we need to know all the unique words found in all training reviews. The function `get_vocab()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/vocab.py#L5) accomplishes the following: 
* Finds all unique words in all the reviews for a given file
* Returns all these words as a list

The list that `get_vocab()` returns is then passed into the function `write_vocab_to_file()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/vocab.py#L25). As the function name suggests, this function takes the list of unique words and writes them all to the file `vocab.txt.`

#### Embedding Reviews as Feature Vectors
We decided to use the bag-of-words method to embed our reviews. This means that every review is encoded as a 1-dimensional array of size `n` where `n` is the number of unique words (words are found in `vocab.txt`). Each unique word corresponds to an index in the feature vector. Therefore, each index in the feature vector will be either a 1 or 0:
* A value of 1 indicates the presence of that word in the review
* A value of 0 indicates the lack of presence of that word in the review

To make this a little more clear, let's look at an example.
Let's say our vocabulary consists of the following words: 'music', 'song', 'like', 'dislike', 'i', 'this'. We could map the words like this: 

| Word    | Corresponding Index |
| ------- | ------------------- |
| music   | 0                   |
| song    | 1                   |
| like    | 2                   |
| dislike | 3                   |
| i       | 4                   |
| this    | 5                   |

Then, if we had the review "I like this song a lot", the feature vector for this review would be `[0, 1, 1, 0, 1, 1]`. Words not found in the vocabulary are ignored.

Therefore, to start the embedding process, we first create a dictionary that maps the words to indices. This is accomplished in the function `create_dictionary()` [(link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/svc.py#L6), which returns the mapping dictionary. Next, we must use this mapping to create the feature vector for every review in the training data. This process can be seen in the function `prep_data()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/svc.py#L20). This function then returns a 2D array where each row is a feature vector of a single review.

Additionally, the function `get_labels()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/helpers.py#L26) is used to read the labels of all reviews from the training or testing file and returns them in a 1D array. Originally, the data was stored with labels 1 for positive sentiment and 0 for negative sentiment. Since we need to have the labels be +1 and -1, the function `fix_svc_labels()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/sentimentanalysis/helpers.py#L126) takes a label array (returned from `get_labels()`) and changes all 0 labels to -1.

#### Training and Saving the Model
After the data is prepped for training, we create a Support Vector Classifier (SVC from the `sklearn` library) and fit the data. We then test the accuracy of the model on testing data using the `get_accuracy()` function [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/svc.py#L34). If the accuracy exceeds 65%, then we meet our acceptance criteria for this feature, and save the model to a file called `model.sav`. This is done using the function `save_model()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/sentimentanalysis/helpers.py#L133). The file `model.sav` is too large to put in this repository, so it is in our Google Drive [here](https://drive.google.com/file/d/1kNcAHsc8Cc8DfWOgqvNY01wTmZWFupQL/view?usp=sharing).

To test the accuracy of our saved model, run the function `test_model()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/master/backend/sentimentanalysis/svc.py#L44)). This function loads the saved model and uses it to predict the labels of testing data. We then use the `get_accuracy()` function that was previously mentioned to get the accuracy on this testing data. If it exceeds 65%, a printed message will indicate that we meet our acceptance criteria for this feature.

It is important to note that the `main()` function in `svc.py` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/sentimentanalysis/svc.py#L62) is run to fully train and save the model.

#### Integrating the Model to Run on All Posts Made by Users
Now that we have a functioning classifier, we can use it to detect sentiment in new posts made by users. To make integration easy, we created the file `integrate.py`, which includes the following 3 functions:
* `get_model()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/sentimentanalysis/integrate.py#L8) 
  * This function uses a helper function found [here](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/sentimentanalysis/helpers.py#L138) to load and return the model
* `get_mapping()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/sentimentanalysis/integrate.py#L13)
  * This function returns the same mapping dictionary as used for training, so that we can embed new posts as feature vectors in an identical manner as was done in training.
* `get_sentiment()` [(Link to code)](https://github.com/UM-EECS-441/musicsharingnetwork/blob/ee1a92e6c3bdf1f68f85c005697e035d64ac827d/backend/sentimentanalysis/integrate.py#L17)
  * This function is used to predict sentiment on new posts and has 2 outputs: 
    * A boolean for sentiment (True for positive sentiment, False for negative sentiment)
    * A sentiment score
      * The absolute value of the sentiment score indicates the strength of the sentiment. A value closer to 0 represents a weak sentiment (i.e slightly positive or slightly negative), and a value closer to 1 indicates a strong sentiment (i.e very positive or very negative). 
  * Our backend server uses this function to store the sentiment and its strength whenever a user makes a new post.

At this point we have fully implemented and integrated the Sentiment Analysis feature.

## Spotify Audio Features

The Spotify Audio Features API is how we we identify relevant features of a song in order to update the user's attribute vector. The query takes in a track ID and returns a list of attributes and that song's corresponding score for that attribute. The song characteristics that we take into consideration are:

* acousticness
* danceability
* energy
* instrumentalness
* liveness
* loudness
* speechiness
* valence
* tempo

A detailed explanation of each attribute and the way that they are scaled can be found [here](https://developer.spotify.com/documentation/web-api/reference/tracks/get-audio-features/).

