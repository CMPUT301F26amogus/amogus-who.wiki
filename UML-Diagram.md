https://lucid.app/lucidchart/93daf050-5d36-4b70-82c3-97db61bf1bac/edit?viewport_loc=-2083%2C-640%2C3098%2C2429%2C0_0&invitationId=inv_11a2bb34-4948-4491-bc01-13a5414e3a9f

https://drive.google.com/file/d/14kFcczuaNTqa351tR0eYwcSYi5-ie72n/view?usp=sharing

# Class UML

<img width="100%" alt="Amogus - CRA(2) drawio" src="https://github.com/user-attachments/assets/18be602f-4ee6-4225-b806-c6e9a811e2a8" />


***

# Concept Example Sequence UML's

## Update() Sequence 
<img width="75%" alt="Update Function Diagram" src="https://github.com/user-attachments/assets/c83c5dd8-96d6-4577-a706-06b7493e218c" />

***

### Update() example
**In the body of a view class**
```kotlin
/** update
* uses the model object passed to it in order to call getter-functions to retrieve needed data
*
* var myData is a private variable of the view that it uses to hold displayed data, it is initialized in the body of the view function
* @param model  is a model object, when the model calls notify update() it gives itself as a parameter
*/
override fun update(model: M) { 
   myData = model.getMyData()
}
```
** **NOTE:** 
- The only time the view classes have an object of model and can call model functions is in update().
- update() consists of **ALL** get-functions that any view will call of their model.

***

### getter-function example
** **In the body of a model class** **
```kotlin
/** getMyData, some manner of getter-function
*  grabs specified document of some data class and returns an object of said data class
*  data class is dependent on what the getter-function is supposed to retrieve
*
* @return output   an object of some data class that the getter-function was supposed to retrieve
*/
open fun getMyData() {
   /** (think about lab 5) */
   // access documents database
   // ...
   // val output = .toObject(...) 

   return output
}
```

***

## Edited Element Sequence

 
<img width="100%" alt="Edit element diagram" src="https://github.com/user-attachments/assets/5d02180a-35aa-4fbb-9a54-3c38aaada2fe" />


### alter-data-function example
** **In the body of some model class** **
```kotlin
/** editCampsite
* makes changes to a specified campsite in the database
*
* @param old   a Campsite object that is to be changed in the database
* @param new   a Campsite object that is to the updated version of the old one
*/
open fun editCampsite(old: Campsite, new: Campsite){
   /** change old to new in the database (think about editCity() for the ListCity Firebase Lab) */
   // databaseRefrence.document(documentPath = old.id).set(new)
   
   /** after each data-altering function notifyObservers() should be called */
   notifyObservers()
}
```

### Example of notify Observers()
** **In the body of the model super-class** **
```kotlin
/** notifyObservers
* calls the respective update() functions for all of it's observers
*
* goes through each view object in the observers list and calls it's respective update() function,
* passing itself as the model parameter for update()
*
* observersList is the private list of views belonging to this model object
* observer is an individual view object from observersList
*/
private fun notifyObservers() {
   for (observer in observersList) {
      observer.update(this)  // the model passes itself for the model parameter of update()
   }
}
```


