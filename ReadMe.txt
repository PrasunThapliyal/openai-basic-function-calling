24 Sept 2025
============

---------------------------------
ref: Setting up development environment (Javascript)
	https://platform.openai.com/docs/libraries?language=javascript

Create and export an API key
	https://platform.openai.com/api-keys
		Sign in with Google
		No Credit Card Asked

	Bash
		export OPENAI_API_KEY="your_api_key_here"
		
		OpenAI SDKs are configured to automatically read your API key from the system environment

Install an official SDK (Javascript)
	To use the OpenAI API in server-side JavaScript environments like Node.js, Deno, or Bun, you can use the 
	official OpenAI SDK for TypeScript and JavaScript. 
	Get started by installing the SDK using npm or your preferred package manager
	
	npm install openai

Extend the model with tools
	Give the model access to external data and functions by attaching tools. 
	Use built-in tools like web search or file search, 
	or define your own for calling APIs, running code, or integrating with third-party systems

	import OpenAI from "openai";
	const client = new OpenAI();

	const tools = [
		{
			type: "function",
			name: "get_weather",
			description: "Get current temperature for a given location.",
			parameters: {
				type: "object",
				properties: {
					location: {
						type: "string",
						description: "City and country e.g. Bogotá, Colombia",
					},
				},
				required: ["location"],
				additionalProperties: false,
			},
			strict: true,
		},
	];

	const response = await client.responses.create({
		model: "gpt-5",
		input: [
			{ role: "user", content: "What is the weather like in Paris today?" },
		],
		tools,
	});

	console.log(response.output[0].to_json());

Execute the code with 
	Bash
		node example.mjs (or the equivalent command for Deno or Bun). 
	
	In a few moments, you should see the output of your API request.
---------------------------------
---------------------------------
---------------------------------
Interaction at the terminal
--
root@Prasun2024Dell:~/dev/AI/OpenAI/basic_function_calling# npm install openai

added 1 package in 1s


root@Prasun2024Dell:~/dev/AI/OpenAI/basic_function_calling# node example.mjs 
{"id":"resp_68d4313717d8819381b0a780ca72da12087451c2ceb974a8","object":"response","created_at":1758736695,"status":"completed","background":false,"billing":{"payer":"developer"},"error":null,"incomplete_details":null,"instructions":null,"max_output_tokens":null,"max_tool_calls":null,"model":"gpt-5-2025-08-07","output":[{"id":"rs_68d43137b8748193af24d0efc6a16b2d087451c2ceb974a8","type":"reasoning","summary":[]},{"id":"fc_68d4313b23148193b03b5676d9fdb3f3087451c2ceb974a8","type":"function_call","status":"completed","arguments":"{\"location\":\"Paris, France\"}","call_id":"call_98LsWazmyQhlCSgRrCsxM0LT","name":"get_weather"}],"parallel_tool_calls":true,"previous_response_id":null,"prompt_cache_key":null,"reasoning":{"effort":"medium","summary":null},"safety_identifier":null,"service_tier":"default","store":true,"temperature":1,"text":{"format":{"type":"text"},"verbosity":"medium"},"tool_choice":"auto","tools":[{"type":"function","description":"Get current temperature for a given location.","name":"get_weather","parameters":{"type":"object","properties":{"location":{"type":"string","description":"City and country e.g. Bogotá, Colombia"}},"required":["location"],"additionalProperties":false},"strict":true}],"top_logprobs":0,"top_p":1,"truncation":"disabled","usage":{"input_tokens":64,"input_tokens_details":{"cached_tokens":0},"output_tokens":342,"output_tokens_details":{"reasoning_tokens":320},"total_tokens":406},"user":null,"metadata":{},"output_text":""}
root@Prasun2024Dell:~/dev/AI/OpenAI/basic_function_calling# 
---------------------------------
Formatted response
{
  "id": "resp_68d4313717d8819381b0a780ca72da12087451c2ceb974a8",
  "object": "response",
  "created_at": 1758736695,
  "status": "completed",
  "background": false,
  "billing": {
    "payer": "developer"
  },
  "error": null,
  "incomplete_details": null,
  "instructions": null,
  "max_output_tokens": null,
  "max_tool_calls": null,
  "model": "gpt-5-2025-08-07",
  "output": [
    {
      "id": "rs_68d43137b8748193af24d0efc6a16b2d087451c2ceb974a8",
      "type": "reasoning",
      "summary": []
    },
    {
      "id": "fc_68d4313b23148193b03b5676d9fdb3f3087451c2ceb974a8",
      "type": "function_call",
      "status": "completed",
      "arguments": "{\"location\":\"Paris, France\"}",
      "call_id": "call_98LsWazmyQhlCSgRrCsxM0LT",
      "name": "get_weather"
    }
  ],
  "parallel_tool_calls": true,
  "previous_response_id": null,
  "prompt_cache_key": null,
  "reasoning": {
    "effort": "medium",
    "summary": null
  },
  "safety_identifier": null,
  "service_tier": "default",
  "store": true,
  "temperature": 1,
  "text": {
    "format": {
      "type": "text"
    },
    "verbosity": "medium"
  },
  "tool_choice": "auto",
  "tools": [
    {
      "type": "function",
      "description": "Get current temperature for a given location.",
      "name": "get_weather",
      "parameters": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "City and country e.g. Bogotá, Colombia"
          }
        },
        "required": [
          "location"
        ],
        "additionalProperties": false
      },
      "strict": true
    }
  ],
  "top_logprobs": 0,
  "top_p": 1,
  "truncation": "disabled",
  "usage": {
    "input_tokens": 64,
    "input_tokens_details": {
      "cached_tokens": 0
    },
    "output_tokens": 342,
    "output_tokens_details": {
      "reasoning_tokens": 320
    },
    "total_tokens": 406
  },
  "user": null,
  "metadata": {},
  "output_text": ""
}
---------------------------------
---------------------------------
---------------------------------
Github

echo "# openai-basic-function-calling" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/PrasunThapliyal/openai-basic-function-calling.git
git push -u origin main
---------------------------------
