# Similarity search 
During sprint 0 we got our chatbot to be able to access the dataset descriptions and be able to accurately return the specific ones the user wants which of course implies that the user should know exactly where the information he wants is stored which is not our case. So in that case the LLM needs to get them all and return only relevant information which we found out is impossible due to token limitations. So we decided to implement an extra step before that. Once the user sends a query a similarity search is first run on all dataset descriptions using the Dutch nlp model in order to return the 3 most similar dataset descriptions. Of course, we do this so we can incorporate it into the app by running it after every user query and passing only the matching datasets to the LLM so it can then use these to form an answer.

# How does the process work
![image](uploads/a8ee06e04b6b88c0a1693e33dffe4629/image.png)

* Load Dutch Language Model: We load a Dutch language model provided by spaCy (nl_core_news_sm). This model allows us to tokenize, parse, and analyze Dutch text.

* Process User Query: When the user enters a query, we pass it through the Dutch language model (nlp) to obtain a processed document (user_query_doc). This document contains tokenized and parsed representations of the user's input.

* Calculate Similarity Scores: For each dataset description, we do the following:

Process the dataset description using the Dutch language model to obtain a document (description_doc).
Calculate the similarity between the user query document and the dataset description document using the similarity method provided by spaCy. This method computes the similarity score between two documents based on word vectors and linguistic features.

# Output
* Running the similarity search test which is apart from the main application we can see that it indeed returns the description that matches best with the user's query with the relevant similarity score and dataset ID which would both help us once we integrate it in the main application to only pass the relevant datasets to the LLM instead of everything.
![image](uploads/dd127d04535bdbe2f2ae206219c00bac/image.png)
 

## User Feedback
For us to have the best version of our app, we know how important users' input is. Therefore, we created a section on the app where the user can write their opinion about the app, and also rate it using emojis. There is a form on the frontend part that connects to a MySQL database that stores all of the input and organizes it based on the date and time it was submitted.

![image](uploads/b76a3232646b57d742f65664494c34d0/image.png)

### Why MySQL
MySQL is fast, reliable, scalable, and easy to use. It was originally developed to handle large databases quickly and has been used in highly demanding production environments for many years.  

#### Creating and connecting
We created the connection between the front end and database in a separate Python file where we create and display the table.

![image](uploads/42d9b1e56d32b2e9e39397dc49ca0e6f/image.png)

### Submitting and getting the feedback 
![image](uploads/e2af10fed2a2654dca272ba7694599ce/image.png)

![image](uploads/126ad7ff0c2c2843b39f514331f5dd61/image.png)

# Openai Api 

The openai api is unable to access locally stored files but we managed to work around that using function. 

![image](uploads/09dd0a218ebbe4c603fd06916b08bc3f/image.png)

As per the official documentation we are able to define and describe functions for the openai api to use. The api is given a list of functions with their parameters if any and using the function_call parameter we give it the option to use them when ever it finds it necessary.

![image](uploads/c003b262acb6a58eb552df0202aa37ec/image.png)

Also, we are able to force the api to use a function if we need it to for example to set a wanted format for its output by specifying what function to use in the function_call field.

![image](uploads/9ae024ffcb394b459af2f510e0308af3/image.png)

![image](uploads/24bd865024dfac1d58baed8447e58c47/image.png)

Using these methods we allowed the api to interact with our local documents by sending the function return statements back to the api. In doing so, the api is able to look into the dataset description and access their content at will. 

However we ran into a new problem with the token limitations, both gpt-3.5 and gpt-4 can't process datasets as they generate too many token as can be seen bellow.

![image](uploads/bfa113ebbb7f96231f9f3fbe3001e78c/image.png)

![image](uploads/ca7b2fa0d46db1c4d65f7525fb1526cb/image.png)

We tried implementing some optimization like column selection but we haven't been able to bring the token count to an acceptable value.

![image](uploads/5c087e602dd5e25bf0bb2c02aff08c99/image.png)

In order to remedy this, we looked into alternative ways to process dataframes like the "datasloth" and  "pandas_llm" libraries. These libraries seemed promissing at first glance when looking into their documentations and tutorias;

![image](uploads/b20fb25265911c9ed935d751f777a8b8/image.png)

https://medium.com/@alessioricco/unlocking-the-power-of-natural-language-querying-with-pandas-llm-b94d23cf78d4

https://pypi.org/project/pandas-llm/

![image](uploads/31647513f29eb7a39d389ff0b47905cc/image.png)

https://github.com/ibestvina/datasloth

However, in practice, datasloth appears to be deprecated and pandas_llm simply did not work.

![image](uploads/6b4b8c7789c299431949a795128da4e4/image.png)

![image](uploads/e090f893d0b2dfbf50b6d9af3630b713/image.png)

Then, after some additional research we found out about a Langchain project that uses OpenAI models to process pandas dataframes through natural language queries and the results seems promissing.

![image](uploads/46d4a4b7e55ac3db335a2402b7f0b271/image.png)

# Wobby API integration

We were provided a custom API to help us better filter and select datasets based on topics expressed by the user when interacting with the chatbot. This will come in handy as all the dataset descriptions are in Dutch, though we did manage to accurately retrieve datasets on our own. We do hope this API will result in an increase in accuracy. 

![image](uploads/ae495dd2b30d2de864dd19dc32c31b18/image.png)

## Connecting the OpenAI client to the Streamlit interface

So far the system could only answer in the terminal when running the main app, so we created a connection to the user interface using the OpenAI key:

![image](uploads/b245727950136f3b723e5481656eca36/image.png)

![image](uploads/e847b4e7e0988a18dc3f2ff73cd8855e/image.png)

## Displaying the data frames and plotting

The user can ask questions about the data stored in the datasets, but it can't see any visualizations or the contents of these datasets.

To do that, I created a function that gets the ID of the function and returns the .parquet file in a data frame format. Now the user can see, download, or search for values from the dataset.

![image](uploads/f12e7c0f6423827ae83a9b42625f4bb4/image.png)

After giving the agent specific instructions about the visualization, it can perform the most optimal graph for the data and guide the user through the analyzing and visualization process.

# Testing
## DeepEval
For testing our Chatbot we decided to use DeepEval in order to evaluate it's accuracy and cohesion. 
In the first types of tests we tested the accuracy of responses the LLM returns to different scenarios that might occur.
The tests work as follows:
* The variable input mimics a user input, and actual_output is a placeholder for what your application's supposed to output based on this input.
* The variable retrieval_context contains the retrieved context from your knowledge base, and AnswerRelevancyMetric(threshold=0.5) is an default metric provided by deepeval for you to evaluate your LLM output's relevancy based on the provided retrieval context.
* All metric scores range from 0 - 1, which the threshold=0.5 threshold ultimately determines if your test have passed or not.
Example:
![image](uploads/5632b41c4b2c4bba39874f8bf7e77002/image.png)

The second type of tests we use are coherence tests.
deepeval provides two types of custom metric to evaluate LLM outputs: metrics evaluated with LLMs and metrics evaluated without LLMs. The coherence tests are the second type. An LLM evaluated metric (aka. LLM-Evals), is one where evaluation is carried out by an LLM. deepeval offers G-Eval, a state-of-the-art framework to create LLM-Evals.
What this tests is if the actual output is logical, has flow and is easy to understand and follow.
Example:
![image](uploads/26c88aeb65b0884e855a39f81de2ac9d/image.png)

## Results of the tests so far
![image](uploads/bcea5955e98f4eb6d58280b2b135aec7/image.png)
![image](uploads/5d83cf517efcba9183244f3d04789dcd/image.png)
![image](uploads/372f2b2b8553fe6d28c215a9cc73d033/image.png)
![image](uploads/fc2e9c3234febc6ffb1eb97d3161e3ef/image.png)

* As you can see there is still a lot of room for improvement which will is our focus going forward. So far we managed to keep the LLM's responses consistent and without errors now we just have to make sure the information retrieval is always right and consistent.

## Changing the way the feedback is stored - Docker 

After pushing the code and having the other teammates run it, we realized that for somebody to be able to run the Streamlit interface they would have to have MySQL installed on their computer, which is not a requirement we want to include in our final application. So, to fix that we will use a Docker file that will help containerize the app and MySQL database.

# Tests V2
After further research and testing we decided to implement all of our tests using G-Eval. As i already mentioned above it is a LLM evaluated metric. The score of each test is calculated by their LLM. Since it is utilising an LLM it can evaluate almost any use case. We made the decision to replace all our test using this method due to the nature of it and the fact that we can customise the evaluation criteria for the different types of tests. That gives us a better accuracy and more flexibility when it comes to evaluating different scenarios.

## Required arguments
To use the GEval, you'll have to provide the following arguments when creating an LLMTestCase:

input (the user query)
actual_output (the output of our own LLM)

## G-Eval
In order to create the custom metric we have given it a name, criteria, evaluation parameters and threshhold.

* name: name of metric
* criteria: a description in natural language outlining the specific evaluation the LLM should do in each test case
* evaluation_params: a list of type LLMTestCaseParams. We have included only the parameters that are relevant for evaluation.
* threshold: the passing threshold, defaulted to 0.5. In order for the test to be considered successfull it should exceed this.

Each test returns us the score and the resoning behind it which will be extremely helpfull going forward trying to imporve our LLM. 
Example of a test: 
![image](uploads/4746419e18ba8ca2f1f7ea4d6ad1c8dd/image.png)
Example result:
![image](uploads/badca5d7f211f8f385950c12eac51be8/image.png)