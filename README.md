## Integration of a Mathematical Calulations with a Chat Completion System using LLM Function-Calling

### AIM:
To design and implement a Python function for calculating the volume of a cylinder, integrate it with a chat completion system utilizing the function-calling feature of a large language model (LLM).

##PROBLEM STATEMENT:
To develop a chat completion system using a Large Language Model (LLM) that performs mathematical calculations through function calling and provides accurate results to user queries.

DESIGN STEPS:
STEP 1:nstall and import the required Python libraries.
STEP 2:Define the pentagon area calculation function and tool.
STEP 3:Execute the function using OpenAI API and display the calculated area.

### PROGRAM:
~~~
import os
import json
import openai
from dotenv import load_dotenv, find_dotenv

_ = load_dotenv(find_dotenv())
openai.api_key = os.environ['OPENAI_API_KEY']

def multiply(a, b):
    """Multiply two numbers"""
    result = a * b
    return json.dumps({"result": result})

functions = [
    {
        "name": "multiply",
        "description": "Multiply two numbers",
        "parameters": {
            "type": "object",
            "properties": {
                "a": {"type": "number", "description": "First number"},
                "b": {"type": "number", "description": "Second number"},
            },
            "required": ["a", "b"],
        },
    }
]

messages = [{"role": "user", "content": "Multiply 125 and 8"}]

response = openai.ChatCompletion.create(
    model="gpt-4o-mini",
    messages=messages,
    functions=functions
)

response_message = response["choices"][0]["message"]
print("LLM response:", response_message)

args = json.loads(response_message["function_call"]["arguments"])
print("Arguments:", args)

result = multiply(**args)
print("Function result:", result)

result = json.loads(result)
print("Result of multiplication:", result["result"])

print("M Darshika")
print("212225220020")
~~~
### OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/24753a50-d896-46e4-a87e-303ded38fb9e" />


### RESULT:
Hence,the python program to design and implement a Python function for converting miles to km, integrating it with a chat completion system utilizing the function-calling feature of a large language model (LLM) is written successfully and executed.
