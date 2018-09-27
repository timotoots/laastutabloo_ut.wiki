The end result will contain a lot of different data to be easily accessible by the users. It is hard to define a lot of functional requirements for the data due to the unambiguousness of the end result and because there are no specific use cases outside of filtering and sorting. For better use of the data, it should meet some specifications.

1. All of the data must end up in a single format. 
2. The data received from various online sites should be updated regularly. 
3. All of the data should contain a note on how often it is updated online.
4. It should be possible to update the data manually at any given time. [Data Update](https://github.com/timotoots/laastutabloo/labels/Data%20Update)  
  4.1. Upon viewing any dataset, the user can also see at what time the dataset was last updated, this helps the user understand if he/she would like to update the information.  
  4.2. The user can update all of the datasets or a specific one through different commands. These commands may be entered through clicking a button.  
  4.3. The command will query the webpage containing the dataset and try to receive any updated information, update any fields and refresh the dataset.  
  4.4. After the update is finished the user will receive a notification. This notification contains details of one of three possible results:  
    4.4.1. The update was successful and notification displays which fields were changed, which were added or which were removed.  
    4.4.2. The update was successful, however no new info was received and no fields were changed.  
    4.4.3. The update was not successful, an error report is given and the last successfully updated list is shown.  
      * If the update was successful, the new list will also include the new timestamp of the update.    
5. The information must be filterable by different variables such as time, location, original dataset, etc.
6. Datasets should contain unique identities as well as similarities to be both extinguishable as well as comparable.
7. The data should include the county, the city or parish, street and as well as any other additional specifications.
8. If possible, the data should include the rough coordinates of the event with a 100 meter accuracy. [Location](https://github.com/timotoots/laastutabloo/labels/Location)  
  8.1. Many of the datasets include detailed locations or even coordinates. This kind of datasets can be viewed on a map with pins detailing the locations of different ID-s.  
  8.2. [Example](https://raw.githubusercontent.com/timotoots/laastutabloo/master/Example_table.bmp): part of an important dataset shows the locations of crimes committed with various additional information as well as Estonian based X and Y coordinates.  
  8.3. The user can zoom in or out on the map to improve the viewing of the data.  
  8.4. The user can switch between map-view or table-view of the data.  
