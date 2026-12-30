

# N8N Introduction Course

## General Concepts

**N8N**: n8n is a digital automation platform that allows you to build, test and deploy AI agents with minimal or not coding.

**AI Agents**: AI agents are autonomous programs that can make decisions, perform tasks, and interact with third apps based on received instructions.

**Automation**: Automation is a set o predictable set of predetermined actions that transfers data from one point to another.

## Architecture of an automation project

![alt text](imgs/image-1.png)

**Front-end:** Whatsapp, web application, forms and so on.
**Back-end:** Supabase, Qdrant ( a vectorial database used to save data as text), and so on.
**Third technologies:** Third APIs, RabbitMQ, Webhooks, Stripe, AI agents like Open IA, DeepSeek and so on.
**Hosting** Docker, third hosting services like Railway, Hostgator, Digital Ocean and so on.

## N8N concepts
**Trigger** It's an event. It's used to call next block/actions. It will initiate or launch your workflow.
**Nodes** Nodes are building blocks that contains your instructions.
**Workflow** It's a set of connected nodes that defines your automation logic.
**Filtering** It's a filter that allows a block proceed or not to the next workflow point.
**Actions** Tasks you want to perform with a piece of data, such as Get, Send, Update, or Delete.
**Apps** It can be any official associated app to n8n. Examples: Notion, Slack, and so on.
**Functions Apps** It can be any function available in an official third app connected to n8n. Examples: A Google Sheet function to delete a row.

## Types of triggers
- **Manual**: It's fired manually to test or execute workflows on demand.
- **Scheduled**: It's fired by a schedule on specific day and date. Ex: Every Friday, every 1 hour, every Monday 5PM.
- **Instant**: It's instantly fired based on some event. Ex: On form submission, on Google Sheet property updated.

## Types of nodes
- **Entry point**: It's the first node of your workflow, the trigger node.
- **Function**: It's a node that executes an actions app function.
- **Exit point**: It's the last node of your workflow. It should be executed to tell your workflow was executed successfully.

## Trigger Nodes
- **Webhook Trigger**: Starts a workflow when it receives an incoming HTTP request (great for integrating external apps).  
- **Cron Trigger**: Executes workflows on a defined schedule (e.g., every hour, daily, weekly).  
- **Interval Trigger**: Runs workflows repeatedly at a set interval (seconds, minutes, hours).  
- **Google Sheets Trigger**: Activates when a row is created/updated in a Google Sheet.  
- **IMAP Email Trigger**: Triggers when a new email arrives in the configured inbox.  

## Data Transformation Nodes
- **Set**: Creates or updates fields in items with fixed values, variables, or expressions.  
- **Function**: Run custom JavaScript across all items in a single function block.  
- **Function Item**: Apply JavaScript logic individually on each item.  
- **Merge**: Combine two input streams (append, merge by key, wait for both).  
- **SplitInBatches**: Breaks a data set into smaller chunks to process sequentially.  
- **IF**: Conditional branching, sending items down true/false paths based on logic.  
- **Switch**: Routes data into multiple outputs depending on matching case values.  
- **Limit**: Restrict the number of items passed forward (useful for testing).  
- **Rename Keys**: Changes property names of fields in data items.  

## API & HTTP Nodes
- **HTTP Request**: Send HTTP/HTTPS requests to external APIs (supports auth, headers, body).  
- **GraphQL**: Perform GraphQL queries or mutations against compatible APIs.  
- **Webhook**: Expose endpoints to receive or return data to external services.  

## Database Nodes
- **MySQL**: Run SQL queries, insert, update, or delete rows in a MySQL DB.  
- **Postgres**: Execute SQL operations in a PostgreSQL database.  
- **SQLite**: Query or update SQLite databases.  
- **MongoDB**: Insert, update, query, or delete documents in MongoDB collections.  

## File Nodes
- **Read Binary File**: Load a file from disk into the workflow as binary data.  
- **Write Binary File**: Save binary workflow data to a local file.  
- **Move Binary Data**: Convert fields from JSON into binary data or vice versa.  

## Messaging & Communication Nodes
- **Email Send**: Sends email via SMTP or third-party email providers.  
- **Slack**: Post messages, read channel data, or manage users in Slack.  
- **Telegram**: Send or receive messages with Telegram bots.  
- **Discord**: Interact with Discord servers (send messages, manage roles/channels).  

## Cloud & Storage Nodes
- **Google Drive**: Upload, download, or search files in Google Drive.  
- **Dropbox**: Manage and move files/folders in Dropbox.  
- **AWS S3**: Upload, download, list, or delete objects from S3 buckets.  

## Utility Nodes
- **Wait**: Pause execution until a specific time or condition is reached.  
- **NoOp**: Does nothing, passes input as output (useful for testing/debugging).  
- **Error Trigger**: Starts when another workflow fails (error handling).  
- **Execute Workflow**: Call another workflow from within the current workflow.  
- **Execute Command**: Runs shell/system commands on the host machine.  


## Useful Nodes
- **HTTP Request**: Send or receive data via APIs.
- **Set**: Define or update data within the workflow.
- **IF**: Add conditional logic to control the flow.
- **Webhook**: Receive real-time data from external sources.
- **Merge**: Combine data from multiple branches.
- **Code**: Add custom JavaScript for advanced logic.
- **Wait**: Pause workflow execution for a defined duration.

## AI Nodes
- **AI Agent**: Used to integrate AI capabilities within the workflow. Use it when you need to reason and access AI tools for decision-making or automation tasks.
- **Basic LLM Chain**: Integrate a basic large language model (LLM) chain for text generation, summarization, or other simple tasks that does not needs reasoning within the workflow.
- **Information Extractor**: Extract specific pieces of information from text using AI models. Use it when you need to parse and retrieve structured data from a regular text within the workflow.
- **Sentiment Analysis**: Analyze the sentiment of text using AI models. Use it when you need to determine the emotional tone (positive, negative, neutral) of text within the workflow and take appropriate actions based on the sentiment.
- **Text Classifier**: Classify text into predefined categories using AI models. Use it when you need to automatically categorize text data within the workflow.
- **Summarization Chain**: Summarize long pieces of text, documents, binary data, or other content using AI models. Use it when you need to condense information into shorter, coherent chunks to generate summaries within the workflow.
- **Question and Answer Chain**: Use AI models to answer questions based on provided context or knowledge. Use it when you need to generate responses to specific queries within the workflow. Its generally used with a vector database or a knowledge base to provide accurate answers.

## Types of memories in N8N
# n8n AI Agent Memory Nodes

| Memory node | Storage | Persistence | Recommended use | Main parameters | Advantages | Disadvantages |
|---|---|---|---|---|---|---|
| **Simple Memory (Window Buffer Memory)** | n8n process memory (RAM) | Temporary; may be lost on restart | Prototyping, learning, simple chatbots | Session Key; Context Window Length | Easy configuration; no external infrastructure; fast access; no additional service costs | No guaranteed persistence; unsuitable for queue mode; limited scalability |
| **Redis Chat Memory** | Redis database | Configurable through TTL and persistence settings | WhatsApp agents, customer support, high-volume conversational agents | Session Key; Session Time To Live (TTL); Context Window Length | Very low latency; automatic session expiration; horizontal scalability; distributed workflow compatibility | Requires Redis infrastructure; RAM consumption; durability depends on configuration |
| **Postgres Chat Memory** | PostgreSQL database table | Persistent | Production agents, commercial agents, auditing, historical conversation storage | Session Key; Table Name; Context Window Length | Durable storage; SQL queries; reporting; backups; Supabase compatibility; distributed workflow compatibility | Requires database infrastructure; generally slower than Redis; requires a data retention strategy |
| **MongoDB Chat Memory** | MongoDB document collection | Persistent | Document-oriented applications, distributed agents, applications already using MongoDB | Session Key; Collection Name; Database Name; Context Window Length | Flexible document storage; horizontal scalability; persistent history; managed hosting available | Requires MongoDB infrastructure; additional operational complexity if already using PostgreSQL |
| **Xata Memory** | Xata managed database service | Persistent | Applications requiring managed cloud-based conversation storage | Session ID; Context Window Length | Managed infrastructure; persistent storage; reduced database administration | External provider dependency; potential subscription costs; vendor lock-in |
**Memory node** | Recommended use | Main parameters | Advantages | Disadvantages |
|---|---|---|---|---|---|---|
| **Chat Memory Manager** | Connected memory provider | Depends on the connected provider | Conversation management, memory summarization, context injection, memory cleanup | Operation Mode; Insert Mode; Delete Mode; Chat Messages; Messages Count; Simplify Output | Retrieve, insert, replace and delete messages; granular memory control; custom memory management strategies | Requires a connected memory provider; additional workflow complexity; potential accidental memory deletion |

> **Note:** Chat Memory Manager is not an independent memory provider. It manipulates the contents of an existing memory provider.

> **Important:** Context Window Length limits the number of previous interactions provided to the LLM. It does not necessarily delete older messages from the underlying database.

## Running N8N locally with Ngrok

1. Download the n8n official image running the command `docker pull n8nio/n8n`
2. Wait for the download, and after it, click on "Run" for run the image.
3. Configure your Ngrok credentials and run the command `ngrok http 5678` to create a Ngrok tunnel for 5678 port.
4. Provide your optional setting informing your container name, port (5678), volume path mirroring and environment variables for your image (if you are using webhook urls, add this environment variable too). Example:
![alt text](imgs/image.png)
1. Click on "Run" to start the image and wait for the container starts.
2. The n8n application will be available at your generated Ngrok URL.
3. Register and authenticate on the application.

## Running N8N locally with Ngrok and definitive domain

This tutorial is useful for keep using the same Ngrok domain instead needing configuring it again every time the container restarts or the temporary domain expires.

1. Clone this [repository](https://github.com/Joffcom/n8n-ngrok).
2. Edit .env file to use your Ngrok domain and your Ngrok Auth token.
3. Edit the ngrok.yml file passing your Ngrok's domain.
4. Run docker-compose up to start the container.
5. Use the application normally.

## Listening to webhooks using Tally forms
1. Check if the container image was created supplying a environment variable for WEBHOOK_URL.
2. Create a new Webhook node (not Respond to Webhook node), select the method POST because we are listening a form submission that is performed using POST method, and copy the Test URL.
3. Register and authenticate on [Tally](https://tally.so/dashboard). At dashboard, click on "New form", then "Use a template", select a template, click on "Use template", and click on "Publish".
4. Click on "Integrations", "Webhooks", click on "Connect", and provide your Test URL generated by your n8n Webhook node, and click on "Connect".
5. On n8n Webhook node click on "Listen for test event".
6. Fill the Tally form an the response will be returned at n8n.

## Configuring Nodes that depends on Google authentication and authorization
1. Access your GCP account.
2. Create a new project and select it.
3. Click on "Services and APIs", click on "Library".
4. Search for the API you want to integrate, eg. "Google Sheets", "Gmail" and so on.
5. Select the desired API and enable it.
6. Configure the Consent Screen.
7. Click on "Credentials", click on "Create", and select "Create OAuth client ID".
8. Select a Application type (generally web), provide a name, add an authorized redirect URI (should contain the HTTPS protocol), and click on "Create".
9. Copy the client id and client secret and download the generated JSON file.
10. Click on the new credential created and click on "Data access", "Add or remove scopes", and enable all scopes and the scope you want to work with, eg. "Google Sheets", "Gmail" and so on.
11. Click on "Audience" and click on "Publish".
12. On n8n, on the node that depends on Google, click on "Select credential", click on "Create new credential", and provide the client id and client secret generated.
13. Execute your service. 

## Configuring Nodes that depends on Redis
1. Create a Redis node.
2. Create a database, a role, and an user providing a name and password for this.
3. Associate this new user into a role with full access scope.
4. On N8N node select "Create new credential".
5. Inform the user, password, host for your database and port. 

## Using Templates
1. Access the left menu and click on "Templates" you'll be redirected to n8n templates website.
2. Choose a template and click on "Use for free".
3. Provide the required credentials. It can very based on the services the template requires, like access to Google Calendar, OpenAI, Google Sheets and so on (you can skip it to be configured later).  

## Using Community nodes
1. Click on your avatar image at bottom at left panel.
2. Click on "Settings", "Community Nodes", and type the name of the community node to install, example: "n8n-nodes-evolution-api" and click on install.

## Working with MCP

MCP is  and it's used to simplify a nodes chain where few nodes executes complex jobs that would be required more nodes and grant the flow keeps working even if third APIs changes if this node was built using MCP protocol. 
**MCP Client**: Is node trigger that can be used to call a MCP server.
**MCP Server**: Is a third node trigger that is used to call the necessaries nodes to execute a set of actions.

### Creating and using a MCP
1. Create your MCP server node adding the tools/nodes you want to work.
2. On the project you want to use it, create a new MCP Client node informing your MCP Server URL to connect to it.

## Calling workflows from external applications.

1. Create the workflow configuring the first node with Webhook Trigger Node and configured to responde as "Using response to Webhook Node".
2. Finishis the workflow creation using the node "Respond to Webhook".
3. Call it on your application. Example:
```typescript
  const callWebhook = async () => {
    try {
      const url =
        "https://steelless-shortsightedly-zaiden.ngrok-free.dev/webhook-test/703c8e04-c3e4-4282-92da-e6d11c0ec3ee";
      const response = await fetch(url, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ message: "Hello from the homepage!" }),
      });
      const data: WebhookPayload = await response.json();
      console.log(data);
    } catch (error) {
      console.error("Error calling webhook:", error);
    }
  };
``` 

## n8n JavaScript Extensions - Built-in Functions

A reference to n8n-specific methods, built-in variables, and workflow helpers. Native JavaScript methods and standard Luxon methods are excluded, except where n8n adds a distinct method signature or instance method.

> Custom data transformation methods and global transformation functions are intended for the expression editor. Workflow-specific helpers may also work in the Code node, depending on the execution mode, version, and configuration.

### 1. String

| Method | Description |
|---|---|
| `base64Encode()` | Encode text into Base64. |
| `base64Decode()` | Decode Base64 into text. |
| `extractDomain()` | Extract a domain from an email or URL. |
| `extractEmail()` | Find the first email address in text. |
| `extractUrl()` | Find the first full URL in text. |
| `extractUrlPath()` | Extract a URL path without its query string or fragment. |
| `hash(algorithm?)` | Generate a hash using the selected algorithm (MD5 by default). |
| `isDomain()` | Check whether the text is a domain. |
| `isEmail()` | Check whether the text is an email address. |
| `isUrl()` | Check whether the text is a URL. |
| `isNumeric()` | Check whether the text represents a number. |
| `isEmpty()` | Check whether the string is empty or missing. |
| `isNotEmpty()` | Check whether the string contains characters. |
| `parseJson()` | Parse JSON text; return undefined for invalid JSON. |
| `quote(mark?)` | Wrap text in quotes and escape internal quotation marks. |
| `removeMarkdown()` | Strip Markdown formatting and HTML tags. |
| `removeTags()` | Strip HTML or XML tags. |
| `replaceSpecialChars()` | Replace special characters with close ASCII equivalents. |
| `toBoolean()` | Convert text to a boolean; recognizes false, no, and 0 as false. |
| `toDateTime()` | Parse a supported date string into a Luxon DateTime. |
| `toJsonString()` | Serialize a string as JSON. |
| `toNumber()` | Convert numeric text into a number. |
| `toSentenceCase()` | Capitalize sentences. |
| `toSnakeCase()` | Convert text into snake_case. |
| `toTitleCase()` | Convert text into title case. |
| `urlDecode(allChars?)` | Decode URL-encoded characters. |
| `urlEncode(allChars?)` | Encode characters for use in URLs. |

[Official String documentation](https://docs.n8n.io/code/builtin/data-transformation-functions/strings/)

### 2. Array

| Method | Description |
|---|---|
| `append(...items)` | Append elements and return the resulting array. |
| `average()` | Calculate the arithmetic mean of numeric elements. |
| `chunk(size)` | Partition an array into smaller arrays. |
| `compact()` | Remove null, undefined, and empty strings. |
| `difference(otherArray)` | Find elements absent from the other array. |
| `first()` | Retrieve the first element. |
| `last()` | Retrieve the final element. |
| `intersection(otherArray)` | Find elements shared with another array. |
| `isEmpty()` | Check whether the array is empty or missing. |
| `isNotEmpty()` | Check whether the array has elements. |
| `max()` | Find the largest number. |
| `min()` | Find the smallest number. |
| `mergeIntoObject(otherArray)` | Combine arrays of objects into a single object. |
| `pluck(...keys)` | Extract values of specified properties from objects. |
| `randomItem()` | Select a random element. |
| `removeDuplicates(keys?)` | Deduplicate, optionally using object properties. |
| `renameKeys(from, to, ...)` | Rename properties in the array's objects. |
| `smartJoin(keyField, nameField)` | Build one object from key-value records. |
| `sum()` | Add numeric elements together. |
| `toJsonString()` | Serialize an array as JSON. |
| `union(otherArray)` | Combine arrays and eliminate duplicates. |
| `unique()` | Eliminate duplicate elements. |

[Official Array documentation](https://docs.n8n.io/code/builtin/data-transformation-functions/arrays/)

### 3. Object

| Method | Description |
|---|---|
| `compact()` | Recursively remove empty fields; nested arrays may become index-keyed objects. |
| `hasField(key)` | Check for a top-level property. |
| `isEmpty()` | Check whether the object has no keys or is missing. |
| `isNotEmpty()` | Check whether the object contains properties. |
| `keepFieldsContaining(value)` | Retain properties whose string values contain the given text. |
| `keys()` | Retrieve property names as an array. |
| `values()` | Retrieve property values as an array. |
| `merge(otherObject)` | Combine objects, preserving the original object's values on conflicts. |
| `removeField(key)` | Delete a named property. |
| `removeFieldsContaining(value)` | Remove properties whose string values contain the given text. |
| `toJsonString()` | Serialize an object as JSON. |
| `urlEncode()` | Generate a URL query parameter string using top-level fields. |

The instance methods `keys()` and `values()` are n8n extensions; JavaScript supplies static equivalents.

[Official Object documentation](https://docs.n8n.io/code/builtin/data-transformation-functions/objects/)

### 4. Number

| Method | Description |
|---|---|
| `abs()` | Return the absolute value. |
| `ceil()` | Round upward to an integer. |
| `floor()` | Round downward to an integer. |
| `round(decimalPlaces?)` | Round to the specified decimal precision. |
| `format(locale?, options?)` | Format a number according to locale and options, including currency. |
| `isEmpty()` | Check for zero, NaN, null or undefined. |
| `isNotEmpty()` | Check for a nonzero, non-NaN numeric value. |
| `isEven()` | Check whether an integer is even. |
| `isOdd()` | Check whether an integer is odd. |
| `isInteger()` | Check whether the value is a whole number. |
| `toBoolean()` | Convert a number to a boolean. |
| `toDateTime(format?)` | Convert a numeric timestamp into Luxon DateTime. |

[Official Number documentation](https://docs.n8n.io/code/builtin/data-transformation-functions/numbers/)

### 5. Boolean

| Method | Description |
|---|---|
| `isEmpty()` | Check for false or missing data. |
| `isNotEmpty()` | Check for true. |
| `toNumber()` | Convert true to 1 and false to 0. |

[Official Boolean documentation](https://docs.n8n.io/code/builtin/data-transformation-functions/booleans/)

### 6. Date (JavaScript)

| Method | Description |
|---|---|
| `toDateTime()` | Convert a JavaScript Date into a Luxon DateTime. |

[Official Date documentation](https://docs.n8n.io/code/builtin/data-transformation-functions/dates/)

### 7. DateTime (Luxon extensions)

| Method | Description |
|---|---|
| `diffTo(otherDateTime, unit)` | Calculate the interval until another date in the specified units. |
| `diffToNow(unit)` | Calculate the interval until the current time. |
| `extract(unit?)` | Retrieve a date or time component as a number. |
| `format(pattern)` | Format a date using a specified pattern. |
| `isBetween(start, end)` | Check whether a date falls between two moments. |
| `isEmpty()` | Check for missing date data. |
| `isNotEmpty()` | Check for existing date data. |
| `plus(amount, unit)` | Add a time interval using n8n's extended two-argument signature. |
| `minus(amount, unit)` | Subtract a time interval using n8n's extended two-argument signature. |

Native Luxon methods such as `setZone()`, `startOf()`, `endOf()`, `toISO()` and `toFormat()` are not n8n-specific. In the Code node, use native Luxon's duration-object signature for plus/minus.

[Official DateTime documentation](https://docs.n8n.io/build/work-with-data/transform-data/expression-reference/datetime.md)

### 8. Global utility functions

| Function | Description |
|---|---|
| `$if(condition, trueValue, falseValue)` | Select a value based on a condition. |
| `$ifEmpty(value, fallback)` | Return a fallback for null, undefined, empty text, empty arrays or empty objects. |
| `$max(...numbers)` | Find the highest number. |
| `$min(...numbers)` | Find the lowest number. |
| `$jmespath(object, expression)` | Query structured JSON with JMESPath. |
| `$fromAI(key, description?, type?, defaultValue?)` | Let an AI agent provide a supported tool parameter. |
| `$getWorkflowStaticData(type)` | Access workflow- or node-scoped static data; changes persist for successful active executions, not manual tests. |
| `numberList(start, end)` | Generate a sequence of integers. |

[Official built-in shortcuts](https://docs.n8n.io/build/code-in-n8n/use-built-in-shortcuts.md)

### 9. Global variables

| Variable | Description |
|---|---|
| `$json` | JSON data of the current item. |
| `$binary` | Binary data of the current item. |
| `$input` | Current node's incoming data. |
| `$itemIndex` | Current item's zero-based index. |
| `$runIndex` | Current node run index. |
| `$now` | Current DateTime in the workflow time zone. |
| `$today` | Beginning of the current day in the applicable time zone. |
| `$env` | Instance environment variables, where permitted. |
| `$vars` | Custom n8n variables. |
| `$secrets` | External secrets accessible from supported credential fields. |
| `$workflow` | Workflow metadata. |
| `$execution` | Execution metadata. |
| `$prevNode` | Previous node metadata. |
| `$nodeVersion` | Current node version. |
| `$version` | Node version in supported expression contexts. |
| `$parameter` | Current node configuration parameters. |

[Official root expression reference](https://docs.n8n.io/build/work-with-data/transform-data/expression-reference/root.md)

### 10. Node input and output methods

| Method or property | Description |
|---|---|
| `$input.all()` | Retrieve every incoming item. |
| `$input.first()` | Retrieve the first incoming item. |
| `$input.last()` | Retrieve the final incoming item. |
| `$input.item` | Retrieve the current incoming item. |
| `$input.params` | Access parameters associated with the input. |
| `$('Node').all()` | Retrieve all output items from a named node. |
| `$('Node').first()` | Retrieve its first output item. |
| `$('Node').last()` | Retrieve its final output item. |
| `$('Node').item` | Retrieve the corresponding linked output item. |
| `$('Node').itemMatching(index)` | Find the linked source item for a given current input index. |
| `$('Node').isExecuted` | Check whether the referenced node has executed. |
| `$('Node').params` | Access the referenced node's parameters. |

[Official node input reference](https://docs.n8n.io/code/builtin/current-node-input/) · [Official node output reference](https://docs.n8n.io/code/builtin/output-other-nodes/)

### 11. Execution and workflow properties

| Method or property | Description |
|---|---|
| `$execution.id` | Unique execution identifier. |
| `$execution.mode` | Test or production execution mode. |
| `$execution.resumeUrl` | Webhook URL for resuming a waiting workflow. |
| `$execution.resumeFormUrl` | Form URL for resuming a waiting workflow. |
| `$execution.customData.get(key)` | Retrieve a custom execution metadata value. |
| `$execution.customData.getAll()` | Retrieve all custom execution metadata. |
| `$execution.customData.set(key, value)` | Store a custom execution metadata value. |
| `$execution.customData.setAll(object)` | Store multiple custom execution metadata values. |
| `$workflow.id` | Workflow identifier. |
| `$workflow.name` | Workflow name. |
| `$workflow.active` | Workflow activation status. |
| `$prevNode.name` | Previous node name. |
| `$prevNode.outputIndex` | Output connector index of the preceding node. |
| `$prevNode.runIndex` | Execution index of the preceding node. |

[Official n8n metadata reference](https://docs.n8n.io/code/builtin/n8n-metadata/)

### 12. HTTP Request variables

Available in supported HTTP Request node expressions, especially pagination.

| Variable or property | Description |
|---|---|
| `$pageCount` | Number of fetched pages. |
| `$request` | HTTP request data. |
| `$response` | HTTP response data. |
| `$response.body` | Response payload. |
| `$response.headers` | Response headers. |
| `$response.statusCode` | HTTP status code. |
| `$response.statusMessage` | HTTP status message. |

[Official HTTP node reference](https://docs.n8n.io/code/builtin/http-node-variables/)

### 13. Item properties

| Property | Description |
|---|---|
| `item.json` | Structured JSON data of an n8n item. |
| `item.binary` | Binary data associated with that item. |

[Official item reference](https://docs.n8n.io/build/work-with-data/transform-data/expression-reference/item.md)

### 14. Binary file properties

| Property | Description |
|---|---|
| `directory` | Storage directory, when available. |
| `fileExtension` | File extension. |
| `fileName` | File name, including extension. |
| `fileSize` | Human-readable file size. |
| `fileType` | General file type, such as image. |
| `id` | Binary storage identifier, when available. |
| `mimeType` | MIME type of the file contents. |

[Official binary file reference](https://docs.n8n.io/build/work-with-data/transform-data/expression-reference/binaryfile.md)

---

### Reference and compatibility

- [Complete n8n expression reference](https://docs.n8n.io/build/work-with-data/transform-data/expression-reference.md)
- [Built-in shortcuts and Code node compatibility](https://docs.n8n.io/build/code-in-n8n/use-built-in-shortcuts.md)

This cheat sheet summarizes documented public expression extensions and common workflow helpers, not every internal or node-specific API.


## PRD and BRD

RD (Product Requirements Document) or BRD (Business Requirement Document)D  are a techinical document used to define the flow scope based on the product or business.
In this example we'll use a car agency PRD.

### Objective
Automate WhatsApp conversations to qualify leads and respond instantly.

### Inputs
- Incoming WhatsApp message (Evolution API)

### Business Rules
- If user asks about price → fetch from database
- If user greets → respond friendly + ask intent
- Maintain conversation memory per user

### Integrations
- Evolution API
- Google Sheets (lead storage)
- OpenAI (response generation)

### Output
- Send contextual response via WhatsApp
- Save/update lead data

### Flow Summary
Webhook → Identify user → Load memory → Generate response → Send reply → Save interaction 

# General tips
- Prefer configuring n8n with Docker and Ngrok using [this repository](https://github.com/Joffcom/n8n-ngrok) because it configures a permanent Ngrok domain persisting the url without resetting it every time the container stops.
- Configure your URL including the protocol because it avoids conflicts and mismatching between the URL server and URL authorized on services like Google.
- At working with forms using webhooks, the form id and webhook path must be exactly the same otherwise the communication wont be succeeded. 
- You should enable each Google API/Service that you need to work with separately and add scopes for it.  
- Do not create an Ai agent with too many responsibilities (too many connected tools), prefer creating separated agents and make them communicate between themselves.
- At working on different projects, keep the each project linked to a separated Google project. Do not mix up projects.
- Avoid using gpt4 mini model for small tasks, prefer using gpt4-o.
- At working witch tools linked to an AI Agent, the ability to enable the correct tool will depend on how strong and well formed your prompt is. Having too many tools does not means all these tools will be executed, but are possible to be executed according to your prompt.
- Use PineCode to store data on vector database when RAG is needed. RAG will be needed when it's necessary to add an external/private context (like a database containing business data) to the AI model instead relying only on the global training database.
- Always configure the correct dimension of an index at working with an index database.
- If some recourse is not being listed, check if the credentials for that resource was provided.
- At working with workflows that uses webhooks and you want to put it on production, use the production URL on the webhook service and activate your flow, otherwise it won't work.
- Work with third nodes that were built using MCP protocol always as possible cause it grants the flow continues working if something changes on third APIs.
- At launching your automation to production when it's hosted in some VPS, pay attention on the webhooks production URL, it must very similar for test (with 'test' string) and production (without 'test' string) environments.
- At working with chats, use the Sentiment Analysis node to feel if your client is speaking in a positive, neutral or negative tone.
- Do not feed a vectorial database with table data.
- Pay attention to not connect nodes incorrectly otherwise the flow won't work as expected.
- At working with nodes locally that depends third containers, like Evolution API for example, you should always connect to it through host.docker.internal instead localhost.
- In test development a workflow only executes once. To execute your workflow several times you need to use production URLs and activate the workflow (it can be executed just with Docker container running, no necessary maintain the aplication running in the browser.).
- At working with file uploads, the file to upload value input should be "data" or the same name as the BLOB file.
- Never use a personal Whatsapp number to test n8n workflows, since it will trigger on every real message.
- Do not activate configs on EvolutionAPI dashboard you are not sure, since it can alter the correct flow functionality.
- Build each agent with a single responsability and conect them for solve more complex automations.
- Awalys include a path for each webhook link to easily identify it at calling it.
- Use `Filter` node instead of `If` node if you have not a false condition or decision.
- Always only starts creating an automation flow after understanding the business process through a solid PRD (Product Requirements Document) or BRD (Business Requirement Document).
- Never install an isolated n8n, or another application directly in a VPS, install the Ubuntu SO, and so install the applications you need.
- At debugging errors on EvolutionAPI, do not trust in the UI, check the container logs.
- Do not use Ngrok with Evolution API for production applications because it can invalidate session in some time. If it happens, you need to recreate the EvolutionAPI container and create, connect, and configure a new instance.
- Always install the needed community nodes before creating or importing a template to avoid conflicts.
- At working with some workflow linked to some credential, add the env in the .env file of the n8n image and create a Code node to read it instead using it directly in the workflow.
- Add a dedicated env car on the EvolutionAPI image containing its EvolutionAPI API Key to allow requests only from Evolution (avoid attacks from clients liks Postman or Insomnia)
- Always add human attendence node on all attendence overflow. 
- Use .first() instead of .item() at reading previous output data if there are IF, Merge, Redis, or another node that can changes the flow in your flow.
- Enable MESSAGE_UPSERT event on EvolutionAPI dashboard, ottherwise you will not able to see the executions on N8N and always create a filter to bypass event.message_upsert if fromMe is true.
- Use safe data reading using Optional Chaining Operator (?) at reading possible undefined data from previous nodes.
- Always use memory tied to user number and calculator on AI agent tools to a more dinamic and natural conversation.
- On finishing your workflow with RespondToWebhook node, your Webhook first node trigger must be configured to 'Using response to Webhook Node'.
- Use Redis keys to communicate between flows. Example: On a payment flow, you can store the orderId with status "pending", and so when the second flow is called, you can call the second workflow and when the webhook is called, it automaticallys updates the data on Redis.
- Always create a mind map before start creating the automations. It will help to not loose the logic.
- Use conditional prompts at configuring conversation agents to dynamically adjust responses based on user inputs or context, and include fallback responses for cases where none of the conditions are met.
- WhatsApp holds messages for a linked device while it's offline. When Evolution isn't connected, WhatsApp's servers keep a queue of messages addressed to that device. When it reconnects, the server sends the queued messages first, in batches, and waits for Evolution to confirm each batch. So, new messages only arrive after the queue is cleared.
- Always use community nodes whenever possible to get available a lot of third-party integrations and leverage existing solutions and avoid reinventing the wheel to create third-party integrations, as they are often maintained and updated by the community.
- Some Google integrations like Google Drive, Google Sheets, and Google Calendar require enabling specific APIs in the Google Cloud Console and obtaining the necessary credentials to authenticate with those APIs. Check [this lecture](https://www.udemy.com/course/n8n-course/learn/lecture/50821997#overview) for guidance.
- If the workflow executions stops in a specific node, check the node's configuration, input data, and any connected nodes to identify the cause of the failure. Additionally, you can mark the option "Always Output Data" to ensure the node produces output even if it encounters an error.
- At building agents that will perform complex tasks based on prompt inputs, use Think tool node to enable the agent to plan and reason about its actions before executing them, improving decision-making and overall performance.
- Use the Structured Output Parser Node to organize and structure your workflow logically, making it easier to understand, maintain, and debug complex automation flows.
- Your whole automation relies and is based in the agent, so it's crucial creating a solid prompt strategy and ensuring the agent is well-configured to handle the tools it has access to and in the correct order.
- Use intereative prompting to iteratively refine the agent's responses based on feedback and evolving context. Use the upfront promprting to set the full context when you know exactly what the task is.
- Turn the option "Automatically passthrough binary images" on the AI Agent node when dealing with binary images to ensure it will be correctly passed through the workflow without being lost or corrupted. With it off you would to paste the binary data manually between nodes, which can be error-prone and cumbersome.
- Its possible changing the text density using the Summarization Chain node by configuring the chunk size and chunk overlap for the generated summaries.
- At working with JSON in N8N, use "JSON" global keyword to manipulate and transform data effectively using the Javscript functions available within the workflow nodes, and use "{{$node['NodeName'].json}}" to reference and extract specific nodes as needed.
- At manipulating JSON data in N8N, always ensure you are referencing the correct node and the correct data type. Check the JSON visually and use the correct operations to access and transform the data as needed (Number(), String(), Array(), Object(), and Boolean()).
- At working with the Code node, keep in mind that only an array of items can be returned as output. Ensure that your code returns an array of objects, where each object represents an item with its respective JSON data. For example: `return [{ json: { key: 'value' } }];`. You can not return a single object or any other data type directly; it must always be wrapped in an array of items.
- N8n has a lot of built-in functions that extend the capabilities of JavaScript within workflows, allowing you to manipulate strings, arrays, objects, and other data types efficiently without writing extensive custom code.
- Use the Recursive Text Splitter node to break larger text into smaller chunks and provide more accurate data responses.
- If possible format the original PDF base file removing images and unnecessary elements to simplify text extraction and improve processing accuracy.
- Use the node Answer Questions with Vector Store to connect your conversational agent to a vector store created previously, enabling it to retrieve relevant information and provide accurate responses based on the stored data.

### Human attendence flow

Client send message to the flow (owner number) => Consult Redis if there is some key block living for 4 hours for the client number => If positive, do nothing (to allow human attendence), if negative execute flow normally
Owner send message to the flow responding a client => Register on Redis a key to block the client number for 4 hours => Then owner and client can have a normal conversation out the flow

---

#automation #ai #course

**Related:** [[using_evolution_api]] | [[evolution_api_mismatch_explanations]] | [[chatbots]] | [[using_supabase-postgres_node]]
