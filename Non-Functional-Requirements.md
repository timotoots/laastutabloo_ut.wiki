# Non-functional requirements
1. The [features](#features) of the application should be intuitive and easy to learn for new users in [less than 60 minutes](#ease-of-use).  
2. For an experienced user, using any of the [features](#features) should not take more than 5 minutes.  
3. The Open Data API [(ODA)](#parts-of-the-open-data-api-(ODA)) will be built on top of [CKAN software package  ](https://docs.ckan.org/en/2.8/)
4. Parts of the [ODA](#parts-of-the-open-data-api-(ODA)) should be made in separate packages, with the possibility of publishing them as open-source plugins  
5. Plugins must be well-documented, covering all functionalities of the plugins  
6. The application should support most common web browsers (Chrome, Firefox)  
7. Input of large datasets (100MB+) must be supported by the application

# Features:  
The end product will be used by non-IT people, which means that the following features must be usable without coding knowledge:  
* Add/Edit/Remove resource links  
* Select which parameters to import from raw data (query builder)  
* Sets of selected parameters can be saved as presets  
* Sets of parameters can be loaded from presets  
* Output of preset must be viewable as a preview  
* Create text formatters  
* Output of text formatters must be viewable as a preview  
* Select regions by which to filter data  
* Select timeframes by which to filter data  

# Ease of use  
Ease of use will be measured by letting randomly selected first-time users perform each of the tasks enlisted in [features](#features) after giving them a brief overview of the application. The time to perform all of the tasks is then measured.

# Parts of the Open Data API (ODA)  
The following parts of the ODA should be done in plugins:  
* CKANEXT_CONVERTER  
  * Used to convert different data formats (CSV, XLS, JSON, etc.) to CSV  
  * Supports customization of the datasets  
* CKANEXT_TEXTVIEW
  * Used to build queries  
  * Supports the use of query presets  
  * Outputs a displayable format for the "Laastutabloo" display  

# Platform  
* GitHub will be used as the main repository  
* Plugins should be made in separate forks  
* Tasks should be assigned using the issue tracker  
* Good features will be pushed upstream  
* Finished plugins must be well-documented  
