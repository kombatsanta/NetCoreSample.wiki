The solution is a .Net Core solution with a Angular 4.x web client. The Projects included in the solution are:
* CoreRepository - Database model using EntityFrameWork
* CoreService - Retrieves and manipulates data in CoreRepository
* CoreWebAPI - A WebAPI that calls methods in CoreService
* CoreDataContract - "ViewModels" used by CoreNG, CoreService and CoreWebAPI
* CoreNG - Web client, calls are made to CoreWebAPI

***

[[/images/CoreNetSample.jpg|ALT TEXT]]