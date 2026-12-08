# ASP.NET SignalR Real-Time Push Notifications with SQL Dependency

A sample ASP.NET MVC application demonstrating how to implement real-time push notifications using **ASP.NET SignalR** and **SQL Server SqlDependency**.

The application monitors changes to a SQL Server database table and sends notifications to connected browser clients when new records are added. Users can view the notification count and retrieve notification details through a browser-based notification panel.

## Features

- Real-time push notifications using ASP.NET SignalR
- SQL Server change detection using SqlDependency
- Automatic notification registration and re-registration
- Live notification count updates in the browser
- Notification details retrieved through an AJAX request
- Browser-based notification panel displaying newly added records

## How It Works

The application combines SQL Server Query Notifications with SignalR to deliver database-driven updates to browser clients.

1. SQL Server Service Broker is enabled for the application database.
2. The application registers a SQL dependency using `SqlDependency`.
3. SQL Server notifies the application when a relevant database change occurs.
4. The server-side notification handler receives the change event.
5. SignalR broadcasts a notification message to connected clients.
6. The browser updates the notification count.
7. When the user opens the notification panel, an AJAX request retrieves the latest notification details.

## Technologies Used

- C#
- ASP.NET MVC
- ASP.NET SignalR 2.x
- SQL Server
- SQL Server SqlDependency
- SQL Server Service Broker
- ADO.NET
- jQuery
- AJAX
- Visual Studio 2013

## Project Structure

```text
signalr-sql-dependency-push-notification/
│
├── PushNotification/
│   ├── Controllers/
│   ├── Models/
│   ├── Hubs/
│   ├── ...
│
├── Database Scripts/
│
├── packages/
├── PushNotification.sln
└── README.md
```

## Prerequisites

Before running the application, ensure you have:

- Visual Studio with ASP.NET MVC development support
- SQL Server
- A SQL Server database with Service Broker support
- .NET Framework version compatible with the project
- NuGet package dependencies restored

## Setup and Configuration

### 1. Clone the Repository

```bash
git clone https://github.com/sumuongit/signalr-sql-dependency-push-notification.git

cd signalr-sql-dependency-push-notification
```

### 2. Configure the Database

Create the `PushNotificationDB` database and execute the database scripts provided in the `Database Scripts` folder.

The application uses the `PersonInformation` table to demonstrate database change notifications.

### 3. Enable SQL Server Service Broker

Execute the following SQL command against the application database:

```sql
ALTER DATABASE PushNotificationDB
SET ENABLE_BROKER WITH ROLLBACK IMMEDIATE;
```

### 4. Configure the Connection String

Update the SQL Server connection string in the application's configuration file:

```xml
<connectionStrings>
    <add name="sqlConString"
         connectionString="YOUR_SQL_SERVER_CONNECTION_STRING"
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

Replace the placeholder with your database connection details.

### 5. Restore NuGet Packages

Open `PushNotification.sln` in Visual Studio and restore the required NuGet packages.

### 6. Run the Application

Build and run the application using Visual Studio.

The application initializes SQL Dependency and establishes the SignalR connection when the application starts.

## Testing Real-Time Notifications

After launching the application, execute the following SQL statement to insert a new record:

```sql
USE PushNotificationDB;
GO

INSERT INTO dbo.PersonInformation
    (PersonName, PersonPhoneNo, PersonAddress, CreateDate)
VALUES
    ('John Doe', '0123456789', 'Dhaka, Bangladesh', GETDATE());
GO
```

When the database change is detected, the application sends a SignalR notification to connected browser clients.

The notification count is updated, and users can open the notification panel to view the newly added record.

## Screenshots

The application demonstrates two main UI components:

- **Notification Alert:** Displays the updated notification count.
- **Notification Details:** Displays information about newly added records.
  **Notification Alert:**
![Push Notification](https://github.com/sumuongit/signalr-sql-dependency-push-notification/blob/master/PushNotification/Images/PN1.PNG)

**Notification Detail:**
![Push Notification](https://github.com/sumuongit/signalr-sql-dependency-push-notification/blob/master/PushNotification/Images/PN2.PNG)

## Important Notes

- SQL Server Service Broker must be enabled for SQL Dependency notifications to work.
- SQL Dependency notifications have query and database configuration requirements.
- The application uses ASP.NET SignalR 2.x and represents a traditional ASP.NET MVC implementation.
- This repository is intended as a sample implementation and may require additional work before production use.

## License

This project is licensed under the MIT License. See the [MIT License](https://github.com/sumuongit/signalr-sql-dependency-push-notification/blob/master/LICENSE) file for details.
