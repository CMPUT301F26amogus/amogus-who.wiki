https://lucid.app/lucidchart/93daf050-5d36-4b70-82c3-97db61bf1bac/edit?viewport_loc=-2083%2C-640%2C3098%2C2429%2C0_0&invitationId=inv_11a2bb34-4948-4491-bc01-13a5414e3a9f

# Update() Sequence 
<img width="75%" alt="Update Function Diagram" src="https://github.com/user-attachments/assets/c83c5dd8-96d6-4577-a706-06b7493e218c" />

```kotlin
// in the body of some view class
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

# Edited Element Sequence
<img width="100%" alt="Edit element diagram" src="https://github.com/user-attachments/assets/99102dab-49cd-43a8-93e1-19d058a196d5" />
