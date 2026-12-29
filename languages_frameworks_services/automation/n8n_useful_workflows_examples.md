# n8n Useful Workflows Examples

## Faq based Rag workflow (chat based on retrieval-augmented generation for replies)

Client sends a message to the workflow => Retrieve relevant documents or information from a knowledge base using a retrieval-augmented generation (RAG) approach => Use the retrieved information to generate a response or take appropriate action => Continue with the normal workflow based on the generated response.

## Human attendance workflow

Client sends a message to the workflow (owner number) => Consult Redis if there is some key block living for 4 hours for the client number => If positive, do nothing (to allow human attendance), if negative execute workflow normally
Owner sends a message to the workflow responding to a client => Register on Redis a key to block the client number for 4 hours => Then owner and client can have a normal conversation out the workflow

## Sentiment analysis workflow

Client sends a message to the workflow using a form or through a specific question made by the agent => Analyze the sentiment of the message using a sentiment analysis tool or API => If the sentiment is negative, trigger an alert to the owner or take appropriate action => If the sentiment is positive or neutral, continue with the normal workflow

## Booking workflow

Client sends a message to the workflow requesting a booking => Check availability using a booking system or calendar API => If available, confirm the booking and update the system => If not available, suggest alternative options => Continue with the normal workflow based on the booking outcome

## Email classification workflow

You receive an email => Analyze the content of the email using a classification tool or API => Categorize the email based on predefined categories (e.g., support, sales, spam) adding a label or tag to the email

## Follow-up workflow

Client sends a message to the workflow => Analyze the message to determine if a follow-up is required (if the client gets in silence for a certain period of time, e.g., 48 hours) => If follow-up is needed, schedule a follow-up task or send a reminder to the responsible party => Continue with the normal workflow based on the follow-up outcome

## Intro workflow

Client sends a message to the workflow => Analyze the message to determine the intent or context of the conversation => Provide an appropriate introduction or response based on the analysis => Continue with the normal workflow based on the introduction outcome

## Sales support workflow

Client sends a message to the workflow requesting sales support => Analyze the message to determine the nature of the sales request => Check the response using a sales knowledge base or CRM system => Provide the appropriate response or take action based on the analysis => Continue with the normal workflow based on the sales outcome