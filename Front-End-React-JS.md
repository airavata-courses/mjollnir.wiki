### React JS

ReactJS is JavaScript library used for building reusable UI components. According to React official documentation, following is the definition −

React is a library for building composable user interfaces. It encourages the creation of reusable UI components, which present data that changes over time. Lots of people use React as the V in MVC. React abstracts away the DOM from you, offering a simpler programming model and better performance. React can also render on the server using Node, and it can power native apps using React Native. React implements one-way reactive data flow, which reduces the boilerplate and is easier to reason about than traditional data binding.

React uses virtual DOM which is a JavaScript object. This will improve apps performance, since JavaScript virtual DOM is faster than the regular DOM. The component and data patterns improve readability, which helps to maintain larger apps.

### React Features

JSX − JSX is JavaScript syntax extension. It isn't necessary to use JSX in React development, but it is recommended.

Components − React is all about components. You need to think of everything as a component. This will help you maintain the code when working on larger scale projects.

Unidirectional data flow and Flux − React implements one-way data flow which makes it easy to reason about your app. Flux is a pattern that helps keeping your data unidirectional.

### Flow of UI

* When the user opens the web application, a login page will be displayed. The login page consists of a component which redirects the user for google authentication.
* Once the user enters the application after the authentication, date time picker and a drop down containing the radar locations will be displayed. 
* If the user selects the date, time, radar location, the data will be sent to the API to sent it to the service to get the heat map image showing weather of the location selected on that particular date and time also selected by the user. 
* Front end uses axios to make API calls to the services.