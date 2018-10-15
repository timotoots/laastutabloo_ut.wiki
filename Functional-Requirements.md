The end result will contain a lot of different data to be easily accessible by the users. It is hard to define a lot of functional requirements for the data due to the unambiguousness of the end result and because there are no specific use cases outside of filtering and sorting. For better use of the data, it should meet some specifications.

1. The application should be able to import datasets of different formats (CSV, JSON, XML etc.) and convert them to CSV. 
2. Users should be able to add/edit/remove data sources. ([UC#1](https://github.com/timotoots/laastutabloo/wiki/Use-Case-1))  
3. The application should update datasets in specified intervals.  
  3.1 Users should be able to specify update intervals for each data source. ([UC#2](https://github.com/timotoots/laastutabloo/wiki/Use-Case-2))  
  3.2 The application should display the update interval and the time of last update for each data source. ([UC#3](https://github.com/timotoots/laastutabloo/wiki/Use-Case-3))  
4. Users should be able to [manually force an update](https://github.com/timotoots/laastutabloo/labels/Data%20Update) for any data source. ([UC#4](https://github.com/timotoots/laastutabloo/wiki/Use-Case-4))  
5. The application should relay information regarding an update:  
  5.1 In case of a successful update, the application should display a notification detailing the results of the update.  
  5.2 In case of an unsuccessful update, an error message is shown as a notification, detailing what went wrong, if possible.  
6. Users should be able to create a subset of any dataset defined by one or more variables (such as time, location etc.). **(Querybuilder)** ([UC#6](https://github.com/timotoots/laastutabloo/wiki/Use-Case-6))  
7. The application should support saving and loading presets for creating the subsets (from FR. #6). ([UC#7](https://github.com/timotoots/laastutabloo/wiki/Use-Case-7)) 
8. All data in the application should have standardized location information if at all possible.  
9. Users should be able to easily select a town/county/area from which to display information. ([UC#5](https://github.com/timotoots/laastutabloo/wiki/Use-Case-5))
10. The application should support the creation of Textviews from datasets. ([UC#8](https://github.com/timotoots/laastutabloo/wiki/Use-Case-8))  
  10.1 Users should be able to select/deselect/reorder columns from datasets to create Textviews.  
  10.2 Users should be able to add text (in addition to columns from datasets) to create Textviews.  
11. The application should support the saving and loading of presets for creating Textviews. ([UC#9](https://github.com/timotoots/laastutabloo/wiki/Use-Case-9))