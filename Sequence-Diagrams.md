# Introduction

This page includes the sequence diagram of each one of our [use cases](https://github.com/bounswe/bounswe2017group3/wiki/Use-Cases). We tried to explain how the classes in [our class diagram](https://github.com/bounswe/bounswe2017group3/wiki/Class-Diagram) interact to accomplish those use cases. But there is one exception: Since our class diagram is actually the diagram of our backend API, the `User Interface` used in the diagrams below is actually not a class. It can be our web interface, Android application or iOS application. It will send a request -most probably an HTTP request- to our backend API and the classes there will take care of the rest. Also, we've omitted some parts of the actual system for simplicity; such as handling the request and redirecting it to the correct receiver (it's the job of the HTTP server), actual database operations (it's the job of the [DBMS](https://www.google.com/search?q=DBMS) and [ORM](https://www.google.com/search?q=ORM)) and details of the user interface (because it can vary heavily depending on which interface).

## Use Case 2 - Login
![login sequence](https://cloud.githubusercontent.com/assets/13895224/23871629/e8a76bc6-0833-11e7-9f08-330ade017ec8.png)

## Use Case 3 - Create an Event 
![create an event sequence](https://cloud.githubusercontent.com/assets/25683353/23874625/07c6fc64-083f-11e7-8905-1905a957eb66.png)

## Use Case 6 - Creating Content
![content creation sequence](https://cloud.githubusercontent.com/assets/25687182/23875554/efbc3f74-084a-11e7-89da-86134a7de782.png)

## Use Case 9 - Adding Tag
![tag sequence](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQWRkaW5nIFRhZyBTZXF1ZW5jZQoKVXNlci0-VXNlciBJbnRlcmZhY2U6IGNsaWNrIG9uIHRoZSAiYWRkIHRhZyIgYnV0dG9uAC8FACQKLT4ic3lzdGVtOiBTAAMFIjogY2FuQWRkVGFnKHRhcmdldDpUYWdnYWJsZSkKAB0QLT4rAC4SYWN0aXZhdGUgUGVybWlzc2lvbgAmEwBlE2hlY2sgaWYgdXNlciBpcyBwZXJtaXR0ZWQKCmFsdAARBmhhABEHAFIGICAgIACBAxIAggIQABAqAIE0GjxUYWc-AGsFAIIyEFVzZXIAXQdpcyByZWRpcmVjdGVkIHRvAIJ0C3dpbmRvdwA4CQCBDhdhZGRzIHRhZyAAVRUAglkUAIMiCGc6VGFnKQCBaidzdWNjZXNzAIE0G3RhZyBpcyBhZGRlZAplbHNlAIMQBmRvZXNuJ3QgaGF2ZQCCUTcAJxwAgkUWc2hvdyBlcnJvciBtZXNzYWdl&s=default)