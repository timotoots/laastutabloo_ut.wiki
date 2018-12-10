## Non Functional Requirements Verification

Initial NFR with appropriate verifications:

1. The features of the application should be intuitive and easy to learn for new users in less than 60 minutes.
The features of the application are very intuitive and easily understandable. The process of adding datasets, modifying them and saving them is easy to learn within a very short timeframe(<60 minutes). Some of the more difficult processes, which have not been fully implemented, however, could take a significantly longer time for adapting with. Such processes are for an example the use of various scripts to help make queryviews.

2. For an experienced user, using any of the features should not take more than 5 minutes.
For a person who is comfortable with the CKAN environment, our project is very easy to handle. Outside of the unimplemented scripting processes nothing should come as a surprise to an experienced user limiting the timeframe below 5 minutes.

3. The Open Data API (ODA) will be built on top of CKAN software package
The Open Data API (ODA) is built on top of CKAN software packages in its entirety.

4. Parts of the ODA should be made in separate packages, with the possibility of publishing them as open-source plugins
The ODA consists of multiple separate packages designed to do different parts of the application such as the archiver and the converter. These packages can be published as open-source plugins for any who would wish to replicate their effects.

5. Plugins must be well-documented, covering all functionalities of the plugins
Plugins written by us are documented thoroughly with roughly at least a line of commentary for every 3-5 lines of code with the exceptions of lists where the process is repetitive and thus intuitive.

6. The application should support most common web browsers (Chrome, Firefox)
The application supports all of the most common web browsers, including both Google Chrome and Mozilla Firefox.

7. Input of large datasets (100MB+) must be supported by the application
The application supports the loading and usage of large datasets (100MB+). With extremely large datasets the process may be slower.
