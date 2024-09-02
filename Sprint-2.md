# Test Imporvements and final state
In our meetings with our client we came to the conclusion that the type of test we mainly want to focus on are the accuracy tests. So what we have created is a couple of batches of tests each batch testing a diiferent type of scenario. The way we have done that i have already talked about in the previous wiki page. Just as a reminder we are using DeepEval's inbuilt LLM for evaluation GEval.
## Accuracy tests
* The metric looks like that 
 - it contains the instructions we give for that batch of tests
 - the threshold the test need to pass in order to be considered successful
 - and finally the elements of the test the LLM should take into account when evaluating.
![image](uploads/163f84a87ea6d15b2999f16712622987/image.png)

The accuracy test were conducted as follows. I first formulated real world questions an every day user can ask based on the information available to the chatbot. After that i went and manually using python found the answer to those questions i have the real answer to compare to the output of the LLM. Without manually finding what the correct answer is we can't actually evaluate how accurate our LLM is. With that in mind all calculations and code can be found in our project under 'answerResearch' the code has been double and sometimes tripled checked so we are sure that we aren't the ones with the worng answer.
The most vital part of the accuracy tests i mentioned first with the picture of the defined metric above. In which you can clearly see the instructions given to the evaluating LLM and that we pass the input(query), actual_output(the one our chatbot generates) and the expected_output(the one we found out manually). 
We ran all the tests we have multiple times using different combinations of gpt versions and temperatures in order to find the best one for our use case. Once we had it we were ready to evaluate it definitely.

### Example of the accuaracy tests 
* We have 15 accuracy tests alone and aorund 16 more of a different type
![image](uploads/56233a55c7917b7ced38393c881cf9f3/image.png)
 
## Conclusion
### Direct question tests
![image](uploads/8fe4172d9cb3f0a58dd29a27657ef600/image.png)
Those will almost never work since it doesnt go according to how we have set up or chatbot. The way we have configured is to lead you towards first finding the right dataset for your problem in order to then answer your question regarding that dataset. So it will almost never directly provide you with an answer with a bit of conversing first. It will always try to suggest you some datasets based on the theme of your question and if then you selected the dataset you want then it will provide you with an answer.
![image](uploads/a232bb5dff16d279c37cea718ba38386/image.png)

### Accuracy tests
![image](uploads/ad986ed1a3075ffd45ffe10b43591bfe/image.png)
One way to avoid the problem i just mentioned is what we did with the accuracy tests. We decided to leave the possibility for a a more experienced users already familiar with the available datasets to be able to directly pose their question as long as they specify which dataset should be used to return an answer. Which is how i formulated the queries of all the accuracy tests. Through them we managed to achieve a deeper understanding of our LLM's abilities and restrictions. It was consistently passing 10 out of 15 tests each time when we ran it which is not that bad but that's still 5 times out of 15 in which it could misslead the user giving him wrong information. Which if he isnt data savy he would never know and just roll with it. The other problemwas that it almost never failed the same tests. It always did fail the same 2 or 3 due to the complexity of them. Since it doesnt understand context and reason it solves the query every time using different methods providing different answers to the same question due to the fact that it simply cannot understand the data the way a professional would. And the last problem were those inconsistencies each time with the different failed tests. One time ot would pass and one wouldn't. That is something that we could't solve in the short time we had but when it comes to our research we think LLMs and AI is just not there yet that we can trust it with handling vital information and providing answers in the data field especially when many big decision in the world are based on available data.
![image](uploads/a8f277d045943f6382f1f04fc5e2515e/image.png)

### Cohesion tests
![image](uploads/a5fee2ddf786651a8691e119496ccba3/image.png)
We wrote those to evaluate the ability of our chatbot to give logical and human readable output to the user's questions. Since the target audience for our product will be complete novices to data and python. We wanted to really make sure that the output of our chatbot is understandable, has flow and is easy to follow for some who doesn't understand anything in the field of data.
The good thing is our chatbot exceeds in the field as it passed every single test of this batch.
![image](uploads/7003ab3e60b55c41450fb127d677caea/image.png)

### Dataset search 
![image](uploads/74f22d36a88303e2c85fa0caa1332567/image.png)
We wanted to test if the chatbot is able to accurately find and return  the right datasets based on the user query. We all know how frustrating it is when you are trying to do something ChatGpt but it gives you false information over and over again. We wanted to save our users from that making sure the chatbot is able to quickly find and return the datasets most relatable to the subject the user is interested in.
![image](uploads/2d7821250f23e8e77578944de8be9c86/image.png)

## Storing the feedback - Google Sheets

After storing the feedback locally, we decided to use a cloud database to store the feedback received from the deployed version of the application. After trying to use Google Cloud SQL, we opted for Google Sheets which is free and easier to access, without having to run the application to query the data from the database.

To do that you just have to enable the Google Sheets API on the GCP and create a credentials JSON file for it. 

![image](uploads/875367843db43cd8b0a14547e60b921d/image.png)

Next, you import that JSON file into your secrets.toml file and choose which Google Sheet you want your app to update. The last step it to add the email generated from your JSON file into the Google Sheets to let the app update the document.

![image](uploads/6cb4e7576db8a268e3ff8694dbbc9fd1/image.png)