**Description**
System user should be able to create dataset subsets by selecting desired variables (FR#6)

**Preconditions**
*  User is logged in with sysadmin priviliges
*  User is on a dataset page

**Primary actor**

User

**Main scenario**
1. User clicks on the variables he wants to create a subset from.
2. User can reorder the variable how he wants by dragging them relative to each other.
3. User clicks "Create subset" to see the view with the variables he has selected.

**Alternative scenarios**
* If the user wants to save the subset to use again later or load a previously saved subset: [UC-7](https://github.com/timotoots/laastutabloo/wiki/Use-Case-7)
* User doesn't select any variables - an empty table is created and a relevant message is displayed.

tasks: [#43](https://github.com/timotoots/laastutabloo/issues/43)

tests: 