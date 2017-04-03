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
![search an item sequence](https://cloud.githubusercontent.com/assets/25671417/24123873/069872ce-0dca-11e7-930f-088edf696101.png)

## Use Case 6 - Creating Content
![content creation sequence 5](https://cloud.githubusercontent.com/assets/25687182/24632144/c01befda-18cb-11e7-846d-8e9cc4321de3.png)

## Use Case 7 - Annotation of the Content
![annotation sequence](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQW5ub3RhdGlvbiBTZXF1ZW5jZQoKVXNlci0-VXNlcjogY2xpY2sgb24gdGhlIGFkZCBhACgKYnV0dG9uACgHK1Bvc3QgU2VydmljZTogYWRkAFIKKHVzZXJJRDpVVUlELHZhbHVlczpNYXA8U3RyaW5nLE9iamVjdD4pCgA3DC0-AEMOY2hlY2sgaWYgaW5wdXQgc3ludGF4IGlzIHZhbGlkCmFsdAAEBgAaBgogICAgAEINLT4AgWIKOjw8Y3JlYXRlPj4AFxI-K0RhdGFiYXNlOiAAIAYAgWgMcmVjb3JkAFoFAB8ILS0-LQCBbw5zdWNjZXNzAHEUAIJQBgAaByAKZWxzZSBpbgCBGx8tAIMGBgAbDSBlcnJvcgCBYwUKCgoKCgoKCgo&s=default)

## Use Case 8.1 - Changing Group Privacy Setting
![change group privacy settings](https://cloud.githubusercontent.com/assets/25799137/24123221/b5d89656-0dcf-11e7-82b8-7fe4e7c786b9.png)

## Use Case 8.2 - Changing User Privacy Setting
![change user privacy setting](https://cloud.githubusercontent.com/assets/25799137/24123295/f70c68d2-0dcf-11e7-9754-9f106ec767a9.png)

## Use Case 9 - Adding Tag
![tag sequence](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQWRkaW5nIFRhZyBTZXF1ZW5jZQoKVXNlci0-K0FjdGl2aXR5IFNlcnZpY2U6IGFkZFRhZyhhABIHSUQ6IFVVSUQsdGFncHJvcHM6TWFwPFN0cmluZywgT2JqZWN0Pik6VGFnCgA8EC0-AEwSY2hlY2sgaWYgdXNlciBoYXMgcGVybWlzc2lvbgoKCmFsdAAFFSAgICAAThEtPlRhZzogPDxjcmVhdGU-PgARFj4rRGF0YWJhc2U6IAAkBiB0YWcgcmVjb3JkAFUFABgILS0-LQCBfxJzdWNjZXNzAGwYVXNlcgAbCmVsc2UAgVYGZG9lc24ndCBoYXZlAIEoIy0AQQdob3cgZXJyb3IgbWVzc2FnZQoKCg&s=default)