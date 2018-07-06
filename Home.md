**Welcome to the cloudco-insurance wiki!**

Cloud Insurance Co. is a fictitious modern insurance company for the 21st century.

The application showcases cognitive and cloud computing ideas in the context of insurance. The company provides its clients with a website and a mobile app.

  ![Home](https://github.com/IBM-Cloud/cloudco-insurance/raw/master/xdocs/logged.png)

The microservice based architecture, running on the IBM Cloud, illustrates how a modern app interacts with the [Watson Assistant](https://console.bluemix.net/catalog/services/conversation) and [Tone Analyzer](https://console.bluemix.net/catalog/services/tone-analyzer) services. Users are managed within the [Cloud Directory of the App ID service](https://console.bluemix.net/catalog/services/app-id). Insurance benefits for individual accounts and the chat logs are stored in databases managed by [IBM Cloudant](https://console.bluemix.net/catalog/services/cloudant).

  ![Architecture Diagram](https://github.com/IBM-Cloud/cloudco-insurance/raw/master/architecture.png)

## Improved experience to file an insurance claim

Filing an insurance claim can be a complex task with many different options, the need to understand the fine lines of your coverage plan, etc.

To solve this customer pain point, Cloud Insurance Co. aims to radically improve the customer support experience by using a chatbot based on Watson cognitive services. This will not only result in more satisfied users, but also free customer agents from doing routine work. 

## Real-time conversation tracking and analysis

As clients interact with the chatbot, the conversations they are having are logged for further analysis.

  ![Dashboard](https://github.com/IBM-Cloud/cloudco-insurance/raw/master/xdocs/dashboard.png)

Using [Watson Tone Analyzer](https://console.bluemix.net/catalog/services/tone-analyzer), the company is able to detect positive conversations where the clients got exactly what they wanted, giving an opportunity for a follow-up.

On the opposite, an angry client may be detected too with Tone Analyzer and an alert be triggered to have a customer support person taking over and contacting the client directly.

There will also be cases where the chatbot can not answer the client questions because it was not trained this. Fortunately this can be recorded in the conversation logs. Once recorded, this information can be turned into insights to improve the chatbot conversation model, expanding its scope and its ability to answer client questions.

  ![Conversation](https://github.com/IBM-Cloud/cloudco-insurance/raw/master/xdocs/conversation.png)
