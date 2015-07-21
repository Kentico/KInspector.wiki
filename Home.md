KInspector is an application for analyzing Kentico CMS. It was developed by the consulting department to automatize common tasks. It checks for the CMS performance and health by running a lot of modules. It supports work with the database, filesystem as well as with the API. It's written as a single page application running in the .NET environment.
 
The tool has three parts

- Setup 
    - contains modules that make setup CMS instance easier
    - (e.g.: adding localhost license, adding a user with administration privileges).
- Analysis 
    - contains modules that analyze performance and health
    - (e.g.: Event log errors, Big tables)
- Security 
    - modules checking for potential security issues
    - (e.g.: XSS, SQL injection)