Welcome to the FastNote wiki!

A) This application is called “Fast Note” because it is supposed to save notes in an easy and fast way. The user just needs to hit a button at the application and then it opens a microphone prepared to listen to a speech and convert it into a new note  that is going to be saved in a file Database. The user can also create a new note manually by typing text, and manage then with such operations like “Add”, “Remove” and “Update”.

A.1) System classes:
Main Activity: This is the main class and it manages the first GUI to the user. When it starts, retrieve any notes stored at the file Database and then puts in a list view. It has some button to manage the notes at the application and also a “Info” button to guide the user.

GetDate: This class display a date picker and the user can select a due date to it's note there. When finished, returns the selected date.

GetInputs: This class is used for displaying input fields to the user so it can save a new note and when it finishes, returns the notes information to the main class.

Note: This is a class that is supposed to store notes informations such it's text and also its due date, also with some methods as “toString()” that returns a string with all its variables information.

NotesCollection: This class is used to stored many notes and make some operations with it's list.

ShowInfo: This class displays a textView for the user with some information about the application.

A.2) The system itself is working pretty good, it just has a bug that when you add a lot of notes and you need to scroll, the selection is no longer available to see, because it seems that you cant manage an item from the ListView that it's not beeing seen, so to solve that, when it has more than 5 notes, you can't see the selection anymore, but when you click on an iten, it is being selected.

B)Had some difficulties to generate the Javadoc, but the code is all commented.

C)  































D)
 
  
 
 
 
 
E/F) https://www.youtube.com/watch?v=7UaduEXawv4
