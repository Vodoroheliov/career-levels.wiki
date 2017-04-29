# Career Levels
Career Level is a web application for tracking the employee progress at his career journey. Every user has to complete tasks to go to the next level. The program shows all tasks and benefits for each user. User with admin role can add, edit or remove tasks, benefits and user accounts. Regular user can edit only his finished tasks.

## About web application
The main page consists of the following components: *navigation bar*, *benefits*, *users*, *tasks* and *footer*.

### Navigation bar
* When you are not logged in, navigatin bar consists only of link to home page on left side and sign up and login buttons on right side.
* When you are logged in as regular **user**, there are link to home page on left and logout button on right.
* When you are logged in as **admin**, there are link to home page, logout button and additionally there appears drop down menu with other links to the following pages:
  * All users
  * All tasks
  * All benefits
  * All todo types
  * All benefit types

### Benefits
Here are all the benefits for each career level. For example user of first career level (Internship) has 100% free lunch.

### Users
Here are all users sorted by each career level. You can hover over the user name and see his progress bar.
You can click on the user name to visit his detailed progress page.

### Tasks
Here are all the tasks for each career level that users have to complete to level up.

### Footer
Footer contains contact details and information about organisation.

## Main functions of the application
Each user can have one of two roles: *ADMIN* or *USER*.

**Admin** can visit administrator pages: all-users, all-tasks, all-benefits, todo-types, todo-benefits.
There he can modify each item. For example on all-users page he can add new users, edit or delete.
Also admin can visit progress pages of other users and to promote there career level.

Regular **user** can only visit progress pages (by clicking the employee name on main page). He can modify only his own progress page: he can add finished task, modify it or delete.

When you are logged in as **admin** on main page there appears drop down menu at the navigation bar with other links to the following pages:

### All users
On this page you can see the list of all users with information about them.
You can add new users, edit or delete them. You can click on information button near the user to see his current progress.

### All tasks
This page contains tasks for each career level.
You can create new tasks, edit or delete them.

### All benefits
This page contains benefits for each career level.
You can create new benefits, edit or delete them.

### All todo types
This page contains all todo types (general types of tasks) for each career level.
You can create new todo types, edit or delete them.

### All benefit types
This page contains all benefit types (general types of benefits) for each career level.
You can create new benefit types, edit or delete them.

## Getting Started
These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites
This project was developed using: [Eclipse IDE](https://eclipse.org/) and [MySQL RDBMS](https://www.mysql.com/).

### Installing
1. Run [Eclipse IDE](https://eclipse.org/).
2. Install Spring Tool Suite (STS) plugin for eclipse:
   1. Help -> Eclipse Marketplace...
   2. Write in search bar: Spring Tool Suite
   3. Click install button.
3. Download this repository and extract it in your workspace.
4. Import this extracted maven project:
   1. File -> Import... -> Maven -> Existing Maven Projects
   2. Browse to the location of extracted project.
   3. Click Finish.
5. Install [MySQL server (Workbench)](https://dev.mysql.com/downloads/workbench/)
6. From MySQL Workbench run create_tables_and_insert.sql file located in sql-scripts folder (File -> Run SQL Script...).
7. Before running application configure your application.properties file to set up your database:
   check your database name (MySQL), Replace the user name and password of your database.
   For example:
      * `# Connection url for the database "internship"`
      * `spring.datasource.url = jdbc:mysql://localhost:3306/internship?useSSL=false`
      * `spring.datasource.driver-class-name=com.mysql.jdbc.Driver`

      * `# Username and password`
      * `spring.datasource.username = admin`
      * `spring.datasource.password = 1234`
7. Right click on project name: Run As -> Maven install
8. When project is ready right click on project name: Run as -> Spring Boot App
9. Open your favorite web browser and type in address bar: http://localhost:8080/
10. To login there are two accounts for your convenience:
  #### Admin account:
  * Username: admin
  * Password: admin
  
  #### Regular user account:
  * Username: user
  * Password: user

## Deployment
You can package your Spring Boot web application to jar file that runs on its own web container.
[Deploying Spring Boot Applications](https://spring.io/blog/2014/03/07/deploying-spring-boot-applications)

## Built With
[Maven](https://maven.apache.org/) - Dependency Management

## Authors
* Alexandr Jlobici
* Alexandru Rotari

## License
This project is licensed under the MIT License - see the LICENSE.txt file for details.
