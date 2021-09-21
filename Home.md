![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(100).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(101).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(102).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(103).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(104).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(105).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(106).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(107).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(92).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(93).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(94).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(95).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(96).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(97).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(98).png)
![](https://github.com/16320363/icp-04/blob/main/screenshots/Screenshot%20(99).png)


BIG DATA ANALYSIS AND APPLICATIONS

a. What you learned in the ICP.
In this ICP I have learned Pre-Processing of Twitter Data, Visualizations of Text Data, and Sentimental Analysis of the text data.
b. ICP description what was the task you were performing.
In this ICP we are asked to do Data Pre-Processing and Visualizations of the Twitter Data and Perform sentiment analysis on the given twitter dataset

FOR DATACLEANING AND PREPROCESSING I HAVE USED SOME FUNCTIONS LIKE:
#changes in lower case tweet.lower() #regular expression is used to remove urls punctuations and all #removes user references and #from tweet tweet=re.sub(r'@\w+|#','',tweet) #used to remove urls tweet=re.sub(r"http\S+|www\S+|https\S+",'',tweet,flags=re.MULTILINE) #used to remove punctuations tweet=tweet.translate(str.maketrans('','',string.punctuation)) #used to remove multisapces tweet=re.sub(r'\s+',' ',tweet) #used to remove single characters tweet=re.sub(r'\s+[a-zA-Z]\s+',' ',tweet) #converting in list tweet=list(tweet.split(" ")) #to remove stop words filtered_words=[w for w in tweet if not w in STOPWORDS] #printing only filtered words #removing numeric from given data sets alpha_words=[w for w in filtered_words if w.isalpha()] return " ".join(alpha_words) #POS TAGGING #Tokenizing words : tokenized_words = word_tokenize(sentence)
DATA VISUALIZATION AND ANALYSIS FOR CRITICAL STEPS:
plt.plot(history.history['accuracy']) plt.plot(history.history['val_accuracy']) plt.title('model accuracy') plt.ylabel('accuracy') plt.xlabel('epoch') plt.legend(['train','validation'],loc='upper left') plt.show()
plt.plot(history.history['loss']) plt.plot(history.history['val_loss']) plt.title('model loss') plt.ylabel('loss') plt.xlabel('epoch') plt.legend(['train','validation'],loc='upper left') plt.show().



C)IN TRAIN/TEST SPLIT OF DATA I have faced some problems while importing libraries

F)VIDEO LINK:- https://youtu.be/_t873KgYojI

G) I have learned that how to manipulate data from the given data set.


