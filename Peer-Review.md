**Deadline: 26.11.2018**

### Project to review - [Atom IDE for the Beyond Quantum Programming Language](https://github.com/karljaats/atom-ui-beyondQL)
***

### Code review
The code is neatly written and the files are well organized. The variables are named appropriately to help understand the code, however additional comments to describe the code would be helpful. A few files were commented, but not sufficiently and not all files. These comments could especially be used to help differentiate the code you copied from the java side and the code you have written yourselves. It is difficult to tell whether some of the code copied from the java side package is actually necessary for your project.

### Installation test
Although the installation process is very simple, I feel the process of installing could be a bit more detailed. I would like there to be a short description of the necessary installation files.


### Acceptance test
(Based on the 3rd iteration release notes) The following use cases: UC1, UC24 & UC25, did not work. No immediate error message was shown upon saving code that contains bugs or errors. The only change to the code that provokes an immediate error notification is the removal of the first semicolon after declaring the package. This will turn the background of the following order red. This only works with the first line and any line after it that continues the error, however if a line ends with a semicolon as it is supposed to, none of the following lines will have the red colour as a background regardless of their own previous line. 

Multiple issues originally logged to the 3rd iteration under the project scope remain Open, however they contain information about being pushed up to the 4th iteration. A few of them also explain the reason for such actions. Many of the closed issues also contain details regarding the process making it easier to understand.