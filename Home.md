# Welcome to the ICP5 wiki!

### **Task-1:**


Create a To-Do list using Angular.


In this task, I have built an Angular application to show the list of user entered items.

I have built the code as shown below to push each action item into an array list. 

```
public submitNewItem() {
    if (this.newToDoItem === ''){

    }
    else {
      this.toDoItems.push(this.newToDoItem);
      this.newToDoItem = '';
    }
  }
```


![](https://github.com/ManeeshaKondisetty/ICP5/blob/main/ICP5ToDoApp/src/assets/Image1.png)

After user enters the action items, user can either mark the item as complete or delete the item from the list.

Code built to show the completed items:

```
public completeItem(strikex: string , index: number) {
    this.toDoItems.splice(index, 1);
    this.completedItems.push(strikex);
  }
```

Below is the image showing completed items.

![](https://github.com/ManeeshaKondisetty/ICP5/blob/main/ICP5ToDoApp/src/assets/Image2.png)

Code built to show the completed items:
```
public deleteItem(index: number) {
    this.toDoItems.splice(index,1);
  }

```

Below is the image to show the function of deleting items from the list.

![](https://github.com/ManeeshaKondisetty/ICP5/blob/main/ICP5ToDoApp/src/assets/Image3.png)

SourceCode: [HTML](https://github.com/ManeeshaKondisetty/ICP5/blob/main/ICP5ToDoApp/src/app/app.component.html)

SourceCode: [TypeScript](https://github.com/ManeeshaKondisetty/ICP5/blob/main/ICP5ToDoApp/src/app/app.component.ts)

