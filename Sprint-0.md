# Documentation Sprint 0

# Streamlit

Streamlit is a free and open-source framework to rapidly build and share beautiful machine learning and data science web apps. It is a Python-based library specifically designed for machine learning engineers.

It simplifies the process of creating and deploying an application by allowing you to code in a Python environment and handles the front-end aspect of the application for you. In other words, it lifts the burden of wrighting HTML, CSS and Javascript code.

Since Streamlit is a Python-based library, it works well with other libraries like Pandas or anyother Python library which is crusial for the completion of our project.

To familiarize ourselves with this new interface, we where provided with the official documentation link ; https://docs.streamlit.io/get-started/fundamentals/main-concepts

![Clipboard_2024-02-07-09-35-51](uploads/569861e8f44cf646dac9239fd663d014/Clipboard_2024-02-07-09-35-51.png)

Additionnaly, we found a tutorial playlist on Youtube that covers all the basic principles and other more advanced features like; making a web scaper, an image editor, a UTL shortner, etc... The link to the full Youtube tutorial is the following; https://www.youtube.com/watch?v=RjiqbTLW9_E&list=PLa6CNrvKM5QU7AjAS90zCMIwi9RTFNIIW&ab_channel=NilegProduction

![Clipboard_2024-02-07-09-35-18](uploads/b6c797ed2ce1eca3bae409977e4388ac/Clipboard_2024-02-07-09-35-18.png)

Also, we managed to publicly deploy a basic app using Github and the Streamlit Community Cloud. Here is the tutorial we followed; https://www.youtube.com/watch?v=HKoOBiAaHGg&ab_channel=Streamlit.

![Clipboard_2024-02-07-09-40-06](uploads/49c4af11e8337d44f346a2567fb53db6/Clipboard_2024-02-07-09-40-06.png)

![Clipboard_2024-02-07-09-40-20](uploads/667f11546a820fc8eac79f6fe727cfd8/Clipboard_2024-02-07-09-40-20.png)

# Openai API

The OpenAI API is an artificial intelligence model developed by OpenAI, an artificial intelligence research laboratory. The API provides developers with access to state-of-the-art language models, including the GPT (Generative Pre-trained Transformer) series, such as GPT-3.5.

Here's an overview of the OpenAI API and its uses:

1. **Text Generation**: One of the primary uses of the OpenAI API is text generation. Developers can input prompts or incomplete sentences, and the model will generate coherent and contextually relevant completions based on the input. This can be useful for tasks such as content generation, chatbots, and creative writing assistance.
2. **Language Understanding**: The OpenAI API can also be used for tasks related to language understanding. Developers can use the API to analyze and interpret text, perform sentiment analysis, extract information, summarize documents, and more.
3. **Conversational Agents**: The API can power conversational agents or chatbots by enabling them to understand and generate human-like responses in natural language. Developers can integrate the API into messaging platforms, customer service applications, virtual assistants, and other conversational interfaces.
4. **Content Generation**: Content creators can use the OpenAI API to assist in generating various types of content, including articles, blog posts, product descriptions, and marketing materials. The API can help speed up the content creation process and provide inspiration for writers.
5. **Code Generation**: OpenAI's models are also capable of generating code snippets based on natural language descriptions of programming tasks. This feature can be useful for software development, especially for automating repetitive tasks or assisting developers in writing complex code.
6. **Creative Applications**: The OpenAI API can be used for creative applications such as generating artwork, poetry, storytelling, and music composition. Developers and artists can leverage the API's text-generation capabilities to explore new forms of artistic expression and collaboration.

Overall, the OpenAI API offers a wide range of capabilities for natural language processing and generation tasks, making it a versatile tool for developers across various industries and applications.

More on the topic can be found in the official documentation and explanatory video playlise provided by DataCamp; https://platform.openai.com/docs/introduction https://www.youtube.com/watch?v=hcyOajJfSLs&ab_channel=DataCamp

![Clipboard_2024-02-08-23-25-47](uploads/612da749e60f035eb9fa6a383b9dffca/Clipboard_2024-02-08-23-25-47.png)

![Clipboard_2024-02-08-23-26-49](uploads/9a50307cc4c62c8368fa22b23d9e251b/Clipboard_2024-02-08-23-26-49.png)

The OpenAI API can be utilized to make a highly performant chatbot but is not able to access local datasets to evaluate, process, and derive answers to queries from them.

# Testing accuracy of an LLM - DeepEval

DeepEval is an open source LLM framework that evaluates. It specializes in unit testing, specifically for LLM applications.

In takes into consideration the following metrics:

- hallucination
- answer relevancy
- RAGAS
- G-Eval
- Summarization
- Faithfulness
- Contextual Recall
- Contextual Precision
- Toxicity
- Bias

## This is a diagram of what an ideal evaluation workflow looks like using deepeval

![image](uploads/26c767f3d9c027e11f57e71f4f1b5a1e/image.png)

## Metrics

A metric is a unit of measurement that checks the quality of the code. A _custom_ metric is a type of metric you can easily create by implementing abstract methods and properties of base classes provided by deepeval. They are extremely versitle and seamlessly integrate with Confident AI without requiring any additional setup.

In deepeval, a test case allows you to use evaluation metrics you have defined to unit test LLM applications.

```cython
from deepeval.test_case import LLMTestCase
from deepeval.metrics import AnswerRelevancyMetric

answer_relevancy_metric = AnswerRelevancyMetric()
test_case = LLMTestCase(
input="Who is the current president of the United States of America?",
actual_output="Joe Biden",
retrieval_context=["Joe Biden serves as the current president of America."]
)

answer_relevancy_metric.measure(test_case)
print(answer_relevancy_metric.score)
```

# Use DeepEval for unit testing

The test case is based on five parameters: _input_ (mandatory), _actual_output_ (mandatory), _expected_output_, _retrieval_context_, _cost_, and _latency_. Except for _actual_output_, all parameters should originate from your evaluation dataset.

- An **input** mimics a user interacting with your LLM application. The input is usually a prompt composed of dynamic data embedded in a prompt template.
- An **actual output** is simply the output your LLM application returns for a given input. This is what your users are going to interact with. Typcailly, you would import your LLM application (or parts of it) into your test file, and invoke it at runtime to get the actual output.
- An **expected output** is literally what you would want the ideal output to be. This parameter is optional depending on the metric you want to evaluate.

1. The first step is installing DeepEval via your terminal

   `pip install -U deepeval`
2. Next you're going to login to the Confident AI website

   `deepeval login`
3. Build your own company and retrieve your API key

![image](uploads/fd1bd466964cd0a8cf229ad9b5b3dca8/image.png)

4. Write your test into a .py file

![image](uploads/2b5f3fe9b7ac137976240d52caaa9a02/image.png)

:exclamation:There are several types of tests you can perform with DeepEval. You can do a simple test case, make your metrics and combine them, and even test in bulk.:exclamation:

After the tests are done, the terminal will return a link. Here you can see the outcome of your tests in a visual form.

![image](uploads/4af023dacacf52c5e5fd745a908513ac/image.png)

# Compare hyperparameters

Log hyperparameters into your Python file.

![image](uploads/fa0847d6133fbc4958ba9e95aff38fe0/image.png)

Compare hyperparameters for each test run.

`deepeval test run test_example.py`

![image](uploads/655b9c7101e3ec17bc62cc816cb6d91b/image.png)

# Evaluating Without Pytest

Alternately, you can use DeepEval's evaluate function. This approach avoids the CLI (if you're in a notebook environment), but does not allow for parallel test execution.

```cython
from deepeval import evaluate
from deepeval.metrics import AnswerRelevancyMetric
from deepeval.dataset import EvaluationDataset

dataset = EvaluationDataset(test_cases=[...])

answer_relevancy_metric = AnswerRelevancyMetric()

evaluate(dataset, [answer_relevancy_metric])
```

# LangChain

LangChain is a framework for developing applications powered by language models. It enables applications that:

- **Connect a language model to sources of context** (prompt instructions, few shot examples, content to ground its response in, etc.)
- **Rely on a language model to reason** (about how to answer based on provided context, what actions to take, etc.)

This framework consists of several parts.

- **LangChain Libraries**: The Python and JavaScript libraries. Contains interfaces and integrations for a myriad of components, a basic run time for combining these components into chains and agents, and off-the-shelf implementations of chains and agents.
- **LangChain Templates**: A collection of easily deployable reference architectures for a wide variety of tasks.
- **LangServe**: A library for deploying LangChain chains as a REST API.
- **LangSmith**: A developer platform that lets you debug, test, evaluate, and monitor chains built on any LLM framework and seamlessly integrates with LangChain.

## How to use LangChain for your project

1. Install the langchain library using your terminal

    `pip install langchain`
2. Enable inspecting what exactly is going on inside your chain or agent using LangSmith. This way it's easy to monitor the project's evolution as it gets more and more complex.

    ```py
    import os
 
    os.environ['LANGCHAIN_TRACING_V2'] = "true"
    os.environ['LANGCHAIN_API_KEY'] = "..."
    ```
3. Install langchain-openai to start with a simple LLM chain, which just relies on information in the prompt template to respond.

    `pip install langchain-openai`

4. Import the openai API key.

    ```py
    os.environ['OPENAI_API_KEY'] = "..." 
    ```

    *The openai API key can be obtained by creating an Openai account.
5. Initialize the model

    ``` py
    from langchain_openai import ChatOpenAI

    llm = ChatOpenAI()
    ```
6. Use a prompt template to guide the response. Prompt templates are used to convert raw user input to a better input to the LLM.

    ```py
    prompt = ChatPromptTemplate.from_messages([
    ("system", "You are world class technical documentation writer."),
    ("user", "{input}")
    ])

    # ask a question
    llm.invoke("how can langsmith help with testing?")
    ```

7. Then, make a simple LLM chain and ask the same prompt. Now it should respond in a more proper tone for a technical writer.
    ```py 
    chain = prompt | llm
    chain.invoke({"input": "how can langsmith help with testing?"})

    # convert the message into a string  
    output_parser = StrOutputParser()
    # add it to the chain
    chain = prompt | llm | output_parser

    # ask the question again
    chain.invoke({"input": "how can langsmith help with testing?"})
    ```

### Improve the responds usign retrieval chains


In order to properly answer the original question ("how can langsmith help with testing?"), we need to provide additional context to the LLM. We can do this via retrieval. Retrieval is useful when you have too much data to pass to the LLM directly. You can then use a retriever to fetch only the most relevant pieces and pass those in.

    Beautiful Soup is a Python library for pulling data out of HTML and XML files. It works with your favorite parser to provide idiomatic ways of navigating, searching, and modifying the parse tree. It commonly saves programmers hours or days of work.

First, we need to load the data that we want to index. In order to do this, we will use the WebBaseLoader. This requires installing BeautifulSoup.

`pip install beautifulsoup4`

`pip install faiss-cpu`

```py
from langchain_community.document_loaders import WebBaseLoader
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import FAISS
from langchain.text_splitter import RecursiveCharacterTextSplitter

loader = WebBaseLoader("https://docs.smith.langchain.com/overview")
docs = loader.load()

embeddings = OpenAIEmbeddings()

# build the index in a vectorstore
text_splitter = RecursiveCharacterTextSplitter()
documents = text_splitter.split_documents(docs)
vector = FAISS.from_documents(documents, embeddings)
```
    One of the most common ways to store and search over unstructured data is to embed it and store the resulting embedding vectors, and then at query time to embed the unstructured query and retrieve the embedding vectors that are 'most similar' to the embedded query. A vector store takes care of storing embedded data and performing vector search for you.

    This chain will take an incoming question, look up relevant documents, then pass those documents along with the original question into an LLM and ask it to answer the original question.

 Set up the chain that takes a question and the retrieved documents and generates an answer.

 ``` py
 from langchain.chains.combine_documents import create_stuff_documents_chain

prompt = ChatPromptTemplate.from_template("""Answer the following question based only on the provided context:

<context>
{context}
</context>

Question: {input}""")

document_chain = create_stuff_documents_chain(llm, prompt)

# invoke the chain
response = retrieval_chain.invoke({"input": "how can langsmith help with testing?"})
print(response["answer"]) 
 ```

## Conversation Retrieval Chain

So far, we've covered up code that can only answer one question, but in order for us the build a chatbot, we need to be able insert more than one input.

We need to create a chain that takes in the most recent input and the conversation history and use an LLM to generate a search query.

``` py
from langchain.chains import create_history_aware_retriever
from langchain_core.prompts import MessagesPlaceholder
from langchain_core.messages import HumanMessage, AIMessage

prompt = ChatPromptTemplate.from_messages([
    MessagesPlaceholder(variable_name="chat_history"),
    ("user", "{input}"),
    ("user", "Given the above conversation, generate a search query to look up in order to get information relevant to the conversation")
])
retriever_chain = create_history_aware_retriever(llm, retriever, prompt)

# ask a follow up question
chat_history = [HumanMessage(content="Can LangSmith help test my LLM applications?"), AIMessage(content="Yes!")]
retriever_chain.invoke({
    "chat_history": chat_history,
    "input": "Tell me how"
})

# create a new chain to continue the conversation with these retrieved documents in mind
prompt = ChatPromptTemplate.from_messages([
    ("system", "Answer the user's questions based on the below context:\n\n{context}"),
    MessagesPlaceholder(variable_name="chat_history"),
    ("user", "{input}"),
])
document_chain = create_stuff_documents_chain(llm, prompt)

retrieval_chain = create_retrieval_chain(retriever_chain, document_chain)

# test the code 
chat_history = [HumanMessage(content="Can LangSmith help test my LLM applications?"), AIMessage(content="Yes!")]
retrieval_chain.invoke({
    "chat_history": chat_history,
    "input": "Tell me how"
})
```
## Create an Agent

An LLM agent is an artificial intelligence system that utilizes a large language model (LLM) as its core computational engine to exhibit capabilities beyond text generation, including conducting conversations, completing tasks, reasoning, and can demonstrate some degree of autonomous behavior.

LLM agents are directed through carefully engineered prompts that encode personas, instructions, permissions, and context to shape the agent's responses and actions.

``` py
from langchain.tools.retriever import create_retriever_tool
import os

retriever_tool = create_retriever_tool(
    retriever,
    "langsmith_search",
    "Search for information about LangSmith. For any questions about LangSmith, you must use this tool!",
)

# use the tavily search tool
os.environ['TAVILY_API_KEY'] = "..."

# what tools you want to use for your agent
tools = [retriever_tool, search]
```
#### Create the Agent
`pip install langchainhub`

```py
from langchain_openai import ChatOpenAI
from langchain import hub
from langchain.agents import create_openai_functions_agent
from langchain.agents import AgentExecutor

# get the prompt to use 
prompt = hub.pull("hwchase17/openai-functions-agent")
llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0)
agent = create_openai_functions_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

# invoke the agent to see its response 
agent_executor.invoke({"input": "how can langsmith help with testing?"})

# start a conversation
chat_history = [HumanMessage(content="Can LangSmith help test my LLM applications?"), AIMessage(content="Yes!")]
agent_executor.invoke({
    "chat_history": chat_history,
    "input": "Tell me how"
})
```

# GPT-4

GPT-4 can solve challenging problems with greater accuracy, thanks to its broader general knowledge and problem-solving abilities.

GPT-4 is a large multimodal model (accepting image and text inputs, emitting text outputs) that, while less capable than humans in many real-world scenarios, exhibits human-level performance on various professional and academic benchmarks.

## How to use GPT-4 to build a custom chatbot

#### Create an OpenAI account and retrieve your API key

![image](uploads/9bc06bd0d3199560bced2fe37d973092/image.png)

#### Install the OpenAI Python package

` pip install openai ` 
#### Build a function to call GPT-4 API

![image](uploads/d8a8dc5e5c5ab80d0912fa54f057e52e/image.png)

#### Customize a chatbot with specific knowledge by creating a JSON file
You can create this file manually or use a script to generate it from your data sources.

```angular2html
[
  {
    "role": "user",
    "content": "What are some simple steps I can take to live more sustainably?"
  },
  {
    "role": "assistant",
    "content": "Some simple steps include reducing waste, using energy-efficient appliances, eating less meat, and using public transportation or carpooling."
  },
  {
    "role": "user",
    "content": "Why is reducing meat consumption important for sustainability?"
  }
]
```
#### Upload the dataset on the OpenAI server

![image](uploads/dc2e6f5a9e8589666d3d5df8b9ba7b21/image.png)