# Consuming a REST API using Retrofit2 with the MVVM Pattern in Android

Design patterns are important to help us create cleaner more extensible code with a clear separation of concerns. Understanding how all the Android Jetpack architecture components fit together in the Model View ViewModel (MVVM) design pattern is not a simple task and adding integrating with an API to the mix can increase the learning curve. After doing some research on how to use Retrofit2 to consume an API while following the MVVM pattern, I have put together this tutorial to share what I have learnt.

To consume a REST API using Retrofit2 using the MVVM pattern in Android the you will need to complete the following steps.

Allow permission to use the internet in the app manifest
Obtain developer dependencies for Retrofit2 and the various Jetpack libraries enabling MVVM in Android using Gradle
Create the model to handle the API response
Use Retrofit2 to create an interface of the API
Create a repository and consume the API within the repository using Retrofit2
Create the ViewModel and connect it to the repository
Create the View and connect it to the ViewModel to make the API call via the repository
In the article I will take you through a tutorial of consuming the REST API offered by Google for Google Books using Retrofit2 inside an Android app architected using the Model View ViewModel design pattern in Java.

All of the code samples that will be shown in this article in the tutorial section are available publicly on GitHub 
[Test project link](https://github.com/KirtiKashyap/CandySpaceTest)

Before we jump into the tutorial I will also cover the following.

# What is Retrofit?
# What is MVVM?
# How can the MVVM pattern be applied in Android app development
****What is Retrofit?****
Retrofit is a HTTP client for Android and Java by Square, Inc that simplifies the implementation of integrating with a REST API both for generating requests and handling responses.

Retrofit is easy to use for developers as it automates a lot of the work required to integrate with an API by transforming an Java interface that you write containing annotations and method declarations of the operations on the API that you consume.

Later in the post in the tutorial section I will show an example of how you can use Retrofit2 in our repository to integration with an API.

****What is MVVM?****
MVVM stands for Model View ViewModel and it is a design pattern which enables you to create a separation of concerns from the different components within your app in addition to allowing you to drive the user interface from your model.

In MVVM, the Model is made up of the data models, business logic and application data.

In MVVM, the View is the structure, layout and appearance of what a user will see in your app.

In MVVM, the ViewModel is used by the View to transform data in the model to display in the View.

How can the MVVM pattern be applied in Android app development
Under the banner of Android Jetpack various Architecture Components have been released by the Android development team in part to enable the use of Model View ViewModel design pattern in Android.

Examples of Jetpack Architecture Components used in the MVVM design pattern include:

LiveData
ViewModel
Room
Data Binding
LiveData is an observable data holder that is lifecycle aware. Inside your View you can add an observer to the LiveData so that when the LiveData is updated, your View (for example a Activity or Fragment) is notified so that you can update your user interface with the new data. The ViewModel is generally used to update the LiveData, however LiveData can also be modified in the repository on certain events such as handling an API response.