## About the team

This app was designed and developed by four students in Professor George Muller's CSCI 49000 Data Science course at IUPUI in the Spring of 2017. 

+ **Jennifer Emery** -- Team github organizer and in charge of documentation
+ **Turki Albalawi** -- Used SKLEARN to Retrieved Similarity Matrix, set up slider bars for transmission of similarity percentage
+ **Darasdeep Singh** -- Styled the website
+ **Blake Conrad** -- Set up the Flask server, MySQL database, Python retrieval, Ajax synchronization, and effecitively piped the data through from the backend to the front end set up all web site functionality in terms of submission of buttons, ajax, php, ect..

## About the app

Have you ever been reading a book, and wondered if another section of that book held any similarities? Further, have you even been reading one book and wonder if another author held similar views, or wondered what they thought on the same topic? Well this application is here to answer all of your questions! With this app, you can input a chapter of one book, and find similarities to others.

Version 1 is a rough draft of what is possible. Currently, you are only able to search within The Bible, and chapter similarity is only available within the same book. 

Users can input a book and chapter of the bible, and can get two different outputs depending on what they are looking for. 
If the user enters "Genesis 1" and clicks the "search" button, our application will populate the text of Genesis 1. This comes in handy if a user just wants to read a section of the text and doesn't want to flip through the entire book to find it.
Or, the user can enter "Genesis 1" and click the "Find Similarity" button. In this case, our application finds any chapter of the Bible that have a similarity matching the percentage specified on the slider bar. This is useful for the main use case of our application, a user finding things that are similar to what they are currently reading or interested in.
For this specific example, if the user types "Genesis 1" and specifies 65% similarity, then Genesis chapter 7 will be returned. This makes sense as Genesis 1 talks about creation of the heavens and the earth, and Genesis 7 talks about after God flooded the earth, he re-creates earth through the family of Noah. As you can see, creation is both chapters, leading to the 65% similarity. 