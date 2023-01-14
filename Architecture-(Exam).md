This project is a desktop WPF application. It uses a combination of technologies. These technologies include:
- Desktop application itself written using C# that provide graphical user-interface to users
- Cloud-based relational database to which application connects (Azure SQL Server).
- Third-party provided REST API from which application takes current currency exchange rate (NBU API)

Application is written using Onion architecture which means app is divided into 3 parts:
- BLL which is responsible for business logic 
- DAL which is responsible for interacting with database.
- PL which is responsible for user interface

HTTPS protocol is used for communication between app and REST API, and for communication between DB and app TDS protocol is used.

![deployment_model](https://user-images.githubusercontent.com/57559998/212465475-f715ffd0-485e-4f45-8673-95049716788e.png)