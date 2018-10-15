# Use cases



## UC-1 Editable Data sources
  
###### Users should be able to add/edit/remove data sources (FR#2)  


## UC-2 Editable update intervals  
###### Users should be able to specify update intervals for each data source (FR#3.1)  


## UC-3 Displayable update information
###### The application should display the update interval and the time of last update for each data source (FR#3.2)  


## UC-4 Manual updating
###### Users should be able to manually force an update for any data source (FR#4)  

## UC-5 Selecting data based on the location
**Preconditions**

User is viewing a specific dataset

**Primary actor**

User

**Main scenario**
1. User clicks on the search bar linked to the datasets locations.
2. User types the location he wishes to focus the data on.
3. User can select the location from a dropdown menu based on the dataset.
4. The dataset will update to only contain information regarding the specified location.
5. User can click on the map-view button.
6. The map-view contains only the data linked to the specified region.
7. User can zoom in on the specified region.
8. Upon exiting map-view, the user can remove or edit the specified location.

**Alternative scenario(s)**
* Datasets not containing location-based information do not have these options.
* The dropdown menu will suggest locations based on what the user types to the search bar.

**[Tasks](https://github.com/timotoots/laastutabloo/issues?q=is%3Aopen+is%3Aissue+label%3ALocation)**