
# How to run API + Web

=> open solution in visual studio and  Right click on Solution.
=> Select Configure StartUp Project
=> Choose Multi StartUp Project
=> Select "Start" on the Action for ContactManagement.Api
=> Select "Start" on the Action for ContactManagement.Web
=> Press F5 or click on Start
=> click on Contact on left side panel once site is in running mode

# How to run tests

 Click on test 
=> Select Run All Test

# Architecture notes 
 The Contact Management application is built using a Blazor WebAssembly front-end and a .NET 8 Web API back-end, following a simple layered architecture. 
 The front-end handles user interactions, form validation, and display of contacts, while the API exposes endpoints for creating and retrieving contacts. 
 Data is stored in-memory using a repository pattern, allowing the system to function without a database. The ContactService acts as the service layer,
 containing business logic such as validation and duplicate email checking.

 The project follows a clean separation of concerns: the API controllers delegate to services, which in turn communicate with repositories. 
 Contracts (CreateContactRequest, ContactResponse) define the data exchanged between the front-end and back-end. MudBlazor is used for UI components, 
 providing responsive and consistent design. This structure allows easy testing, maintainability.

# TDD approach

 Creating a valid contact: Ensures that a contact with correct first name, last name, and email is successfully added. 
 This validates that the service correctly maps requests to domain objects and stores them in memory.

 Invalid email validation: Tests that contacts with incorrectly formatted emails are rejected. 
 This ensures that the email validation logic is functioning correctly and prevents invalid data.

 Duplicate email prevention: Verifies that adding a contact with an email already present in the system triggers a DuplicateEmailException.
 This prevents accidental duplication and maintains data integrity.
 
 # MAUI reuse (what you built or how you’d do it)What We Implemented in MAUI

 To run this project
  Right-click on the Maui project.
  Click Set as StartUp Project.
  Click Start.
 
 
 Created a ContactsPage (XAML UI)
 Built a ContactsViewModel
 Used Dependency Injection to inject ContactService
 Used ObservableCollection<ContactResponse> to bind data to UI
 Implemented INotifyPropertyChanged for two-way binding
 Added a CollectionView to display contacts in table format
 Used Command to handle Save button click

 for this I have Reused the existing Shared project that contains:

 CreateContactRequest
 ContactResponse
 ContactService