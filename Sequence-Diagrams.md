# Introduction

This page includes the sequence diagram of each one of our [use cases](https://github.com/bounswe/bounswe2017group3/wiki/Use-Cases). We tried to explain how the classes in [our class diagram](https://github.com/bounswe/bounswe2017group3/wiki/Class-Diagram) interact to accomplish those use cases. But there is one exception: Since our class diagram is actually the diagram of our backend API, the `User Interface` used in the diagrams below is actually not a class. It can be our web interface, Android application or iOS application. It will send a request -most probably an HTTP request- to our backend API and the classes there will take care of the rest. Also, we've omitted some parts of the actual system for simplicity; such as handling the request and redirecting it to the correct receiver (it's the job of the HTTP server), actual database operations (it's the job of the [DBMS](https://www.google.com/search?q=DBMS) and [ORM](https://www.google.com/search?q=ORM)) and details of the user interface (because it can vary heavily depending on which interface).


## Use Case 1 - Registration
![registration sequence](https://cloud.githubusercontent.com/assets/9717121/24082598/e626bd38-0cd0-11e7-9785-06e06dcf263f.png)

## Use Case 2 - Login
![login sequence](https://cloud.githubusercontent.com/assets/13895224/23899636/a11a76d2-08be-11e7-9ff3-1ee672a45817.png)

## Use Case 3 - Create an Event 
![create an event sequence](https://cloud.githubusercontent.com/assets/25683353/24070485/14228164-0bc7-11e7-9b9f-bb9ac03701d8.png)
## Use Case 4 - Create a Group
![](https://cloud.githubusercontent.com/assets/9639399/23903383/10dfafec-08cd-11e7-8b75-c8f2ab2fbe5e.png)
## Use Case 5 - Search an Item
![search an item sequence](https://cloud.githubusercontent.com/assets/25671417/23879658/21eb221a-0857-11e7-951b-c23511506920.png)

## Use Case 6 - Creating Content
![content creation sequence 2](https://cloud.githubusercontent.com/assets/25687182/24118860/5a22b2c4-0dc0-11e7-8360-6cd3f89972ae.png)

## Use Case 7 - Annotation of the Content
![annotation sequence](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQW5ub3RhdGlvbiBTZXF1ZW5jZQoKVXNlci0-VXNlcjogY2xpY2sgb24gdGhlIGFkZCBhACgKYnV0dG9uACgHK1Bvc3QgU2VydmljZTogYWRkAFIKKHVzZXJJRDpVVUlELHZhbHVlczpNYXA8U3RyaW5nLE9iamVjdD4pCgA3DC0-AEMOY2hlY2sgaWYgaW5wdXQgc3ludGF4IGlzIHZhbGlkCmFsdAAEBgAaBgogICAgAEINLT4AgWIKOjw8Y3JlYXRlPj4AFxI-K0RhdGFiYXNlOiAAIAYAgWgMcmVjb3JkAFoFAB8ILS0-LQCBbw5zdWNjZXNzAHEUAIJQBgAaByAKZWxzZSBpbgCBGx8tAIMGBgAbDSBlcnJvcgCBYwUKCgoKCgoKCgo&s=default)

## Use Case 8.1 - Change Group Privacy Setting
![change group privacy setting sequence](https://cloud.githubusercontent.com/assets/25799137/23879227/d3f6dfda-085c-11e7-80d1-ef4399fa780a.png)

## Use Case 8.2 - Change User Privacy Setting
![change user privacy settings](https://cloud.githubusercontent.com/assets/25799137/23880545/5c7d8202-0865-11e7-90cf-8aed2b2dd1c1.png)

## Use Case 9 - Adding Tag
![tag sequence](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQWRkaW5nIFRhZyBTZXF1ZW5jZQoKVXNlci0-K1VzZXIgSW50ZXJmYWNlOiBjbGljayBvbiB0aGUgImFkZCB0YWciIGJ1dHRvbgAwBQAkCi0-InN5c3RlbTogUwADBSI6IGNhbkFkZFRhZyh0YXJnZXQ6VGFnZ2FibGUpCgAdEC0-KwAuEmdldFVzZXJCeUlEKGlkOiBVVUlEABQnY3JlYXRlIABpCABdEwCBER4AgSIGOgA4CSkgAB0maGVjayBpZiB1c2VyIGlzIHBlcm1pdHRlZAoKYWx0ABEGaGEAEQdzc2lvbgogICAgAIF9EgCCfBAAECoAgXEcAGgFAIMpEFVzZXIAWgdpcyByZWRpcmVjdGVkIHRvAINrC3dpbmRvdwA4CQCBCxdhZGRzIHRhZyAAVRUAg1ETYQCCaQk6VGFnKQCBZycAgS0ldGFnIGlzIGFkZGVkCmVsc2UAgxAGZG9lc24ndCBoYXZlAIJRNwAnHACCSBZzaG93IGVycm9yIG1lc3NhZ2U&s=default)