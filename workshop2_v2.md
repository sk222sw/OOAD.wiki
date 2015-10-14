# Workshop 2 v2

[Source code](https://github.com/mj223dg/HappyPirate)

[Diagrams](https://github.com/mj223dg/HappyPirate/tree/master/Diagrams)

[Runnable version](https://drive.google.com/file/d/0Bx3ukLUfYv-3OEtHTjFzdU1RY28/view?usp=sharing)

## Notes

We got critique about our controller method MenuChoice() having direct access to the GUI by calling the Console.WriteLine() & Console.ReadKey(). We fixed this by moving the "show member list type"-method from the controller to the view. We did this because we agreed that it would be a better MVC structure.

Someone also pointed out that we did a call to the DALL directly from the view, and we fixed this by doing small refactoring.

We changed the magic numbers in the controller to enums and updated the class diagram. 

We updated the Show Compact List sequence diagram by adding the return types from the DAL-classes.

The rest of the feedback was mainly about how user friendly the application is, and how the error messages weren't user friendly. We felt that fixing this is out of the workshop's scope and left it as it is.