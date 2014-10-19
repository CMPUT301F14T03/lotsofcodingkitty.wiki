## UML And OOA
* Separate the data manager into two.  One that handles local device data management and one that handles server side data management.
* Interface
    * New data managers now implement an interface for saving and loading.
    * The interface is called by the controller.
* Move the sorting functionality so that it is no longer associated with the post controller.  The views that require sorting will now call the class used for sorting the view's lists.