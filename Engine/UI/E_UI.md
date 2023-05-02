# engine UI

![image](https://user-images.githubusercontent.com/92374803/235654765-d8c4e39e-41c9-40fd-b938-2423c29f22bd.png)

The UI in the game is contained within the UI manager class, which creates all the UI elements (the UI Remote, the Option Bar and array of 6 'view windows', an array of 3 'building windows' and 1 'advisor window'). The UI manager is added as a manager to the GameManager singleton, which calls its Awake, Tick and Draw functions at appropriate points. In turn, the UI manager calls the Init, Tick and Draw functions of its contained UI elements, using for loops when possible, ensuring a more efficient function call than calling each individual element's individual function. 

The UI remote is similar to the UI manager in that it contains arrays of UI elements (in this case, an array of 21 non-specific Buttons, an array of 9 'building buttons', an array of 7 'window buttons', and an array of 8 text objects). It also calls the Init, Tick and Draw functions of these elements in these own, (its own being called by the UI Manager, as a reminder).

The option bar also functions like this, its contained elements being an array of 4 'option buttons', and a vector of 'option windows'.