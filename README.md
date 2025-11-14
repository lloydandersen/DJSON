# DJSON - Denser is faster, cheaper and better
## About
DJSON is a dense JSON format meant for efficient storage of structured information for Human/AI communication. I (Lloyd Andersen) was working on a guided learning app that helps students create lessons from books, articles and textbooks (similar, but better than Notebooklm, Audio is too slow). I designed the prompt and found my self using regular json for tool calls to allow the ai model to interact with the inputted material through a custom search engine (Basically RAG) of the conetnts of folder. When working with tabular data (Finance, Accounting, Statistics, etc.) standard llm models suck and mess up data and formatting. I found they can handle small amounts, but not larger amounts. Now DJSON is not the best choice for this goal, but i decided to not upload all the tabular data, rather run a small python statistic script plus the first 5 rows as a snapshot for ai model. Then the ai model could interact with whole dataset using this information using tool calls. These tool calls could be python scripts and generic statistic tools (python i wrote and LLM called). 

The issue is these tool calls keep stacking up, to where you get catostraphic forgetting and have to redo everything again. So i decided to start designing a language for these tool calls. My first thought was a TOML like language for easy human reading and debugging. This lead to a language called L.O.M.L, Lloyd's Obvious Markup Language. The language was clean, easily parsed, but did not help with our forgetting issue for agentic models and had a direct compeitor language that was better constructed, that already existed before (Forgot the name writing this, will add later). 

The first big idea while working on DJSON, i decided to keep in the json damily to allow easy conversion to and from json as that was the defacto standard and AI models had trained extensibely on JSON format. I as you can tell am not the greatest admirer of json and find the nested structured, a pain to read (just use Styles and formatting Lloyd). The second biggest factor was a recent YT video by Theo at T3. In the begging he make a brief comment about json not being dense enough for tool calls. In that momemnt i had my confirmation to make DJSON. 

DJSON had one main goal: Denser. 

The first goal we solved by removing redudancy and whitespace from json. Lets compare json with DJSON.



Now DSON is its first version, but expect huge changes as I test in the real world. The library is licensed MIT, so feel free to run away with any code. 

I used the following LLM's to help provide feedback and testing data:
Grok 3, Grok 4 and Grok 4 Fast (Best feedback, did not use api)
Gemini 2.5 flash and 2.5 Pro, Gemma models (I found flash and Pro has excellent understanding of the format for production use, gemma models are fine for personal use)
ChatGPT (Random models from both 4 and 5 lineup, did not use api) 

Models not tested on:
Claude (Too expensive, Coding focus)
Perplexity (Potential, more search oriented)
Deepseek (Will test later, API's all run different quantizations and other inference changes causing issues)
Qwen (Same as a deekseek)

## Recommendations
### Production (tool calls)
Gemini 2.5 Flash
Gemini 2.5 Pro

### Production (explaination plus tool calls)
Grok 4 (Slow)
Gemini 2.5 Pro
Chatgpt 5

### Personal/Budget/Testing
Gemma (Free api through Google AI Studio for most people, ultracheap API elsewhere)


## Benefits
-Faster

-Cheaper

-Better

## Ecosystem
### Python
Our python library provides a easy to use parser to handle either local use or server based deployment. This is the key focus on the DJSON library for easy clinet side use and embeeding into python project that utilize ai models. The library is modular, clean and aims to follow pep-8 standards and python 3.14 aligned. 
### Javascript
Our Javascript library is directly embedable into the clients browser to reduce server based load and use under-utlized resources. 
### C
Our c library provides a performance baseline and allows for scaling up server side production and is perfect for bulk conversion used in training or fine tuning datasets. Instead lf running clunky json or other structed data use DJSON.
