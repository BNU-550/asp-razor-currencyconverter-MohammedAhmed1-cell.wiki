# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it? - Git is a version control system that lets you manage and keep track of your source code history.

2. What is commit, push and pull - Commit is a snapshot of the current stage of your program, Push is to push all files and code to your repository and pull is to get back any file that you wish to change.

3. What is clone - Used to target a existing repository.

4. What is branching -  stores a branch as a reference to a commit. In this sense, a branch represents the tip of a series of commits.

5. What is a pull request - It is where another coder wishes to see what work you have done on your code.

6. What is an Issue - is a tracking tool that is integrated with your GitHub repository.

[Reference](https://hackernoon.com/understanding-git-fcffd87c15a3)

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is the process of removing all unnecessary characters from the source code of interpreted programming languages or markup languages without changing its functionality. It's useful because, it's one of the main methods used to reduce load times and bandwidth usage on websites.

[Reference](https://www.imperva.com/learn/performance/minification/)

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap means to boot: to load a program into a computer using a much smaller initial program to load in the desired program, which is usually an operating system. 

Bootstrap accelerates the creation of layouts by providing a great number of templates and ready-made solutions.

The grid system is built on 12 columns.

[Reference](https://f5-studio.com/articles/what-is-user-interface-design-and-why-is-it-important/)

[Reference 2](https://getbootstrap.com/docs/4.1/layout/grid/)

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

The login and sign up are already built in when you start your program. It's also an open-source, server-side web-application framework designed for web development to produce dynamic web pages.

[Reference](https://docs.microsoft.com/en-us/aspnet/identity/overview/getting-started/introduction-to-aspnet-identity)

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

This is called ternary operator, which can be used as if-else. Or in C# 

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm.

[a) Reference](https://towardsdatascience.com/everything-you-need-to-know-about-mvc-architecture-3c827930b4c1)

b) Where should your business logic predominantly reside (Models, Views, or Controllers)?

c) Can you use C# code in your Views? (yes/no – and then explain)

d) Explain the MVVM design pattern used by Razor Pages

[d) Reference](https://www.learnrazorpages.com/razor-pages/pagemodel)

a) Models is the representation of the data being posted to the Controller, the data being worked on in a View or the representation of the domain specific entities. 

Views means the presentation of the model in a particular format.

Controller are responsible for controlling the flow of the application execution.

b) It should be placed inside the controller.

c) Yes because its a cshtml folder and you can also add single c# files to it as well. You can do this by going to the solution explorer => Views Folder => Right-click on “Home” Folder >> go to “Add” >> Click on [New Item] as follow. Select MVC 5 View Page with Layout(Razor) from "Add New Item" window and provide the required name like "ViewPageWithLayout. cshtml" click on "Add" button as follow.

d) The MVVM pattern is applied to applications where the presentation and model share the same layer. Model-View-ViewModel (MVVM) is a software design pattern that is structured to separate program logic and user interface controls. MVVM is also known as model-view-binder. Like many other design patterns, MVVM helps organize code and break programs into modules to make development, updating and reuse of code simpler and faster. The pattern is often used in Windows and web graphics presentation software.

[Reference](https://whatis.techtarget.com/definition/Model-View-ViewModel)