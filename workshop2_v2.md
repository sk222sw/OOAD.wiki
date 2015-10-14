# Workshop 2 v2

[Source code](https://github.com/mj223dg/HappyPirate)

[Diagrams](https://github.com/mj223dg/HappyPirate/tree/master/Diagrams)

[Runnable version](https://drive.google.com/file/d/0Bx3ukLUfYv-3OEtHTjFzdU1RY28/view?usp=sharing)

## Notes

We got critique about that our controller method MenuChoice() have direct access to the GUI by calling the Console.WriteLine() & Console.ReadKey().

We fixed this by moving the select show member list type from the controller to the view. We did this because we agreed that it would be a better MVC structure.