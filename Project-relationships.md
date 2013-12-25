![Project relationships](images/project-relationships.png)

Within the `Explorer++` solution, there are several projects:

* **Explorer++**

    This is the main project. It contains the startup code, manages the toolbars and dialogs and is responsible for saving and loading settings.

* **DisplayWindow**

* **HolderWindow**

* **MyTreeView**

    Manages the tree view (i.e. the folders pane). This includes handling drag and drop, responding to directory and hardware change notifications, and of course, enumerating and inserting directories.

* **ShellBrowser**

* **Helper**

    This project is at the bottom of the hierarchy. It contains miscellaneous helper functionality.