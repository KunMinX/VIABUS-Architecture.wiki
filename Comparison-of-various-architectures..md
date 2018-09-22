## Horizontal comparison of various architectures

Below, I will briefly compare the common MVC, MVP, Clean and AAC architectures.

First, we use two charts to show the class redundancy and functional burden of each structure:

The requirement is to write three pages, List Fragment, Detail Fragment, Preview Fragment, each with at least three Note services and three User services. Q: how many categories and functional matching of each class should be compiled.

|Architecture|Related classes|Count of Classes|
|:--|:--|:--|
|MVC|Fragment:3，Model:2|5|
|MVP|Fragment:3，Presenter:3，Model:3，interface:6|15|
|Clean|Fragment:3，ViewModel:3，Usecase:18，Model:3|27|
|AAC|Fragment:3，ViewModel:3，Model:3|9|

## Defects in MVC architecture 😳

- View, Control and Model depend on each other, resulting in code coupling.

- It is difficult to divide the work, it is difficult to assign View, Control and Model to different people.

- It is difficult to maintain, and there is no middleware interface to buffer, so it is difficult to replace the underlying implementation.

## Features and defects of MVP architecture 🤔

- The MVP architecture is characterized by interface oriented programming. Middleware interfaces are used to connect View, Presenter, Model, and can be replaced seamlessly when there is a new underlying implementation.

- In addition, MVP's View and Model do not have dependencies, so it can be said to decouple the View and Model code.

But the MVP architecture is also flawed. According to my understanding, the original intention of MVP design is to  **let the world have no hard to replace View and Model** . The assumption behind the original intention is that "the underlying logic is stable, but the upper reaches are frequently replaced." Under the guidance of this assumption,  **only Presenter has the independent will and decision power to control UI logic and business logic, while View and Model are only external tools**.

However, such a hypothesis is not practical at most times. Visualization requirements change frequently, and when it comes to visual interaction, there must be modifications to the UI logic, which means that Views and Presenters are involved in each other, increasing the cost of communication between View and Presenter writers.

## Features and defects of Clean architecture 🙂

![image](https://github.com/KunMinX/android-viabus-architecture/blob/master/images/mvp_flow.png)

To address the **ambiguity of Presenter's functional boundaries** , in the Clean architecture, the functions of business logic are transferred to the domain layer, managed by Usecase professionally. Presenter is banned by ViewModel as a buffer for proxy data requests and callbacks for linking data.

The Clean architecture is characterized by **one-way dependence and data driven programming**.  `View > ViewModel > Usecase > Model`.

The one-way dependence of View on ViewModel is achieved through databinding characteristics. The ViewModel is only responsible for proxy data requests, and when the Usecase processes the business returns the result data, the result data is assigned to the observable data binding data, and the View changes depending on the data.

But the Clean architecture is also flawed. The granularity is too fine. A Usecase can handle only one type of request. The data requested by View contains several types and requires at least several Usecase to be prepared. Usecase is tailored to the current view's data needs, so **the reuse rate of Usecase is extremely low, and the project will dramatically increase the class and duplicate the code**.

## Characteristics of AAC architecture 😐

AAC is also a data driven programming. Instead of relying on MVVM features, it writes an observer callback directly in the View to receive the resulting data and process UI logic.

You can completely understand it as a B / S architecture: sending data requests from the Web front end to the Web back end, the back end responds to the result data to the front end after processing, and the front end processes UI logic according to requirements. That is to say, **AAC has completely pressed the business to the Model level**.

## The origin and characteristics of ViaBus architecture 😃

The owner is currently using the Clean architecture, so I decided to skip AAC and write a "message driven programming" architecture based on an understanding of mobile data interaction.

Because of the request and response from the bus to proxy data, it is named ViaBus.

![image](https://github.com/KunMinX/android-viabus-architecture/blob/master/images/viabus_flow.png)

Unlike previous architectures, ViaBus clearly defines what UI is and what is business.

The role of UI is visual interaction. **For this purpose, UI's responsibility is to request data and process UI logic** . The function of a business is to supply data, **so the scope of business responsibility is to receive requests, process data, and return the result data**.

The UI doesn't need to know where the data came from or through, it just sends a request to the bus, and if the business registers a "request handler," then someone will do it. Business doesn't need to know what the UI will do when it gets the data. It just sends back the results to the bus. If the UI registers an "observer responder," then someone will take it and act on the response code.

In this way, with the help of static bus, UI and business are completely decoupled, which fundamentally solves the problem of mutual involvement. In addition, unlike the above architecture, each view corresponds to a Presenter or ViewModel. In ViaBus, the UI in a module can share multiple "business handler" instances, **increasing code reuse by one order of magnitude**.