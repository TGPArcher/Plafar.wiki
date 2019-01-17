# Plafar application architecture
## Overview
![Application Architecture](https://i.imgur.com/GuaR656l.png)

This is the base overview of the architecture used for Plafar application.

The app is split in 2 sub apps:
* Presentation app - a GUI app responsible for displaying data and receiving input from the user
* API app - a REST API app responsible for managing and communicating application data
  * Plugin Pool - this is a very important part of the app but is not considered as a sub app for Plafar. It is used only by the API app. We'll talk later about what the Plugin Pool is.

## Domain
This project contains the data structures used throughout the application (Bill/StoreItem).
As it can be seen from the diagram every sub app is dependent of this project.

## Presentation FX
This project is a GUI app responsible for displaying data and receiving input from the user.
The GUI is created with [JavaFX](https://docs.oracle.com/javafx/2/overview/jfxpub-overview.htm).

Presentation FX has 4 major components:
* API Handler
* Page Handler
* Controllers
* Views

Presentation FX needs data to work with, this data is obtained communicating with the API app via HTTP requests.
But there was the problem that the user would not know that this sub app needs the API from which to get and send data in order to work, and here comes the API Handler.
#### API Handler
This component is used to start api's server when the program start. How it does this?
From the file structure it can be seen that inside the main directory for Presentation FX there is a directory called
"api" where API's executable can be found (Plafar_API.jar). So the API Handler creates a new process by running the api executable and then starts the FX program.

Here comes another problem, the Presentation FX now knows that the API's server has started, but how does it know when it is fully initialized and ready to communicate, and what is the port on which it listens to commands? Below you can see that the API when is fully initialized starts to listen to commands via the standard input (System.in), Presentation FX being the one who started the API now has a reference to its process, through it accesses the standard input and output of the API sub app to execute commands and read the result.
So the FX app does not start till the command "ready" does not produce a result equal with "true".

#### Page Handler
Page Handler is a simple component with the purpose to display views. It is the only component with access to the application stage and receives calls from application Controllers to set a specific page as the active page.
Besides that it also manages the Menu View of the app, Menu being also a view can't just take the whole scene to itself, here the Page Handler makes sure that both the Menu view and whatever page is active now have space on the same scene.

#### Controllers
This component is the one which manages user input and set the views accordingly. Every button leads to a action managed by a controller. They also are the ones who make requests to the API for data to send to views or extract data from the view, converts it to JSON and sends the data to the API to be further processed.
For HTTP requests it has been used the simple and lightweight library [Unirest](http://unirest.io/).

#### Views
View components are the pages of the application, the only part the users sees and can interact with. They contain alignment data, buttons, containers, reference to its controller and action listeners.

## API
This project is a REST API app responsible for managing, processing and communicating application data.
The [Spark](http://sparkjava.com/) micro framework was used to implement the desired functionality of this sub app.
The API was designed after the Onion Architecture or Nth Tier Architecture, its layers are:
* Persistence (data layer)
* Logic (data processing layer)
* API

A important note is also the fact that the API uses the Dependency Inversion design pattern, this means that the only reference the API has to the Logic or Persistence layer is the reference to the abstractions of this layers. The implementation being loaded dynamic as plugins. A plugins is a class implementing the Plugable interface.

The API has 3 major components:
* Plugin Manager
* Core Module
* Controllers

#### Plugin Manager
This component is very important as its role is to load application's plugins dynamically. From the file structure can be seen that the "api" directory has a directory called "plugins" where the plugin jars are located.
> Note: "plugins" folder has a folder "libs" where are located plugin dependencies

At the moment the application requires one plugin for logic and one for persistence related functionality.
> So how does the Plugin Manager load the plugins?

It uses a class PluginLoader which has as purpose to search for jars in the "plugins" folder. The process is simple:
* PluginLoader searches for jars
* Searches inside jar for classes implementing the interface Plugable (which means searching for plugins)
* Then verifies if the plugin can be assignable to the type of plugin the current layer needs
* And then checks for what layer this plugin was made for and then checks the configuration to see if the application is waiting for a plugin with the name of the current plugin, if yes it loads the plugin.
> Wait, what configuration?

Yes, configuration, as a next security check there is a configuration file for plugins where every layer which needs a plugin is configured what name should that plugin have.
The configuration file is called "config.json" and is located in api's directory/config, and represents a dictionary of string keys and string values. The key being the layer name and value the plugin name.

After all plugins were loaded, Plugin Manager makes sure they are properly initialized by calling the plugin's "initialize(String[] args)" method.

#### Core Module
This component is the on responsible of dependency injection in the application assuring a normal workflow, simple said it binds abstractions to their implementation from the loaded plugins.
This component is possible because of [Guice](https://github.com/google/guice) is a lightweight dependency injection framework.

#### Controllers
This component is the one responsible for the server, routes and request defining and management.
Requests are in JSON format, and API uses ResponseStatement as the template response to standardize its communications. In a Response Statement can be found request status code, error message and data.
Controllers are the one which monitor the defined routes and analyze the upcoming requests, convert request body to java ResponseStatements and forward the data to the Logic layer for processing.

> NOTE: The API does not have a static port, at initialization it chooses a free port.

> NOTE: After the API server is up and fully initialized it starts to listen for requests, but the API app starts to listen for commands through standard input and returns the result through standard output. The commands it recognizes are:
* ready - returns "true" if the server is ready to get requests
* port - returns the port on which the server is listening
* shutdown - stops the server and the application terminates

### Plugin Pool
This is the part of the application which is located in the "{app directory}/api/plugins".
It contains all the plugins made to complete the functionality of the app but without registering a direct dependency.

#### Logic Services
This is a plugin designed for logic layer. It is structured as multiple services.

This services are:
* ShopServices - managing everything about StoreItems, adding, editing, deleting, selling...
* BillServices - managing everything about Bills, adding, editing, deleting...
> NOTE: It has access to persistence layer through abstractions (defined in Plafar.Persistence.Abstractions)
#### Persistence SQLite
This is a plugin designed for persistence layer. It is implemented using SQLite database to create and manage a single database file. It is structured as multiple repositories.

This repositories are:
* ItemRepository - this repository manages Store Items objects
* BillRepository - this repository manages Bill objects

> NOTE: It requires SQLite JDBC driver, and it being a jar plugin the program won't be able to load is from classpath so this is why this plugin tries to connect to it at runtime, thus requesting a SQLite JDBC driver jar to be present in the "./api/plugins/libs" directory

_IF THERE IS SOMETHING UNCLEAR OR MISSING PLEASE OPEN A ISSUE!_