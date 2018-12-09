# Project Summary  
As the project was intended for a group of 5 people due to the complexity of the underlying infrastructure (CKAN) and the goals of the project, starting off as a group of 4, it was clear from the start that the scope of the project would be changing over time due to unforeseen difficulties.  
  
The main difficulty we faced already in October, when one of the members of the group decided to not continue with the project. This meant that his planned portion of the work needed to be reassigned to another person, leaving the group in further uncertainty in regards to the actual scope which we could fulfill for the project.  
  
Most of the work before the 4th iteration consisted of struggling with CKAN, the chosen underlying platform. A lot of time was spent to get the group to a stage where actual development could start. Tasks during this period included creating a VM with CKAN installed from source. This enabled us to work and test our code locally, but working on a source installation proved to present additional challenges down the line. These challenges consumed some time, but overall almost all problems we managed to overcome.  
  
During the 4th iteration, the client and the group agreed to regularly meet multiple times a week to work on the project, allowing us to get a lot of the work done more conveniently. The presence of the client was often very helpful, as he continuously provided us with his vision for the project, both in large and small-scale issues, as well as technical assistance at times.  
  
  
# Functional Requirements  
As the scope of the project kept changing, not all of the functional requirements (FRs) set at the start of the project were completed. Here, the following requirements are copied from the initial FR page. For each FR, a note in **bold** is added with a comment regarding the status of the FR.

1. The application should be able to import datasets of different formats (CSV, JSON, XML etc.) and convert them to CSV.  
**Done using ckanext-converter. This process is fully automated, therefore not accessible from the front-end**
2. Users should be able to add/edit/remove data sources. ([UC#1](https://github.com/timotoots/laastutabloo/wiki/Use-Case-1))  
**This can be done on the CKAN webpage, by navigating to Datasets - Choosing a dataset - Manage - Resources - Add Resource. This requires the user to be logged in and having necessary rights**  
**Note: What is referred to as dataset in the FRs, is called resource in CKAN**  
3. The application should update datasets in specified intervals.  
**This is done automatically by running a Python script every 5 minutes which checks all the resources and updates if necessary and able.**  
  3.1 Users should be able to specify update intervals for each data source. ([UC#2](https://github.com/timotoots/laastutabloo/wiki/Use-Case-2))  
  **Implemented using ckanext-scheming**  
  3.2 The application should display the update interval and the time of last update for each data source. ([UC#3](https://github.com/timotoots/laastutabloo/wiki/Use-Case-3))  
  **Implemented using ckanext-scheming**  
4. Users should be able to [manually force an update] (https://github.com/timotoots/laastutabloo/labels/Data%20Update) for any data source. ([UC#4](https://github.com/timotoots/laastutabloo/wiki/Use-Case-4))  
**Not implemented at this point. The user is still able to manually update by uploading a newer version of the resource data file**  
5. The application should relay information regarding an update:  
**As of now, the update information is only accessible in log files**
  5.1 In case of a successful update, the application should display a notification detailing the results of the update.  
  5.2 In case of an unsuccessful update, an error message is shown as a notification, detailing what went wrong, if possible.  
6. Users should be able to create a subset of any dataset defined by one or more variables (such as time, location etc.). **(Querybuilder)** ([UC#6](https://github.com/timotoots/laastutabloo/wiki/Use-Case-6))  
**Implemented using ckanext-editor**  
7. The application should support saving and loading presets for creating the subsets (from FR. #6). ([UC#7](https://github.com/timotoots/laastutabloo/wiki/Use-Case-7))  
**Implemented using ckanext-editor**  
8. All data in the application should have standardized location information if at all possible.  
**Not in the final scope**  
9. Users should be able to easily select a town/county/area from which to display information. ([UC#5](https://github.com/timotoots/laastutabloo/wiki/Use-Case-5))  
**Implemented using ckanext-editor**  
10. The application should support the creation of Textviews from datasets. ([UC#8](https://github.com/timotoots/laastutabloo/wiki/Use-Case-8))  
**Implemented using QueryView**  
  10.1 Users should be able to select/deselect/reorder columns from datasets to create Textviews.  
  **Implemented using QueryView**  
  10.2 Users should be able to add text (in addition to columns from datasets) to create Textviews.  
  **QueryView supports the creation scripts such as custom SQL queries to the database, which can be used to build Textviews**  
11. The application should support the saving and loading of presets for creating Textviews. ([UC#9](https://github.com/timotoots/laastutabloo/wiki/Use-Case-9))  
**Not in the final scope**  
