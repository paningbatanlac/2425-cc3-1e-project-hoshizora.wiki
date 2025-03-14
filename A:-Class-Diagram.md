```mermaid
classDiagram
    class User {
        +String userID
        +String name
        +String email
        +String phone
        +String role  // Client or Staff
        +bookAppointment()
        +cancelAppointment()
    }

    class Appointment {
        +String appointmentID
        +String date
        +String time
        +String status  // Scheduled, Completed, Canceled
        +User client
        +User staff
        +Service service
        +confirmAppointment()
        +rescheduleAppointment()
        +cancelAppointment()
    }

    class Service {
        +String serviceID
        +String name
        +String description
        +double price
        +getServiceDetails()
    }

    class Payment {
        +String paymentID
        +double amount
        +String method  // Cash, Card, Online
        +String status  // Pending, Paid, Failed
        +processPayment()
        +refundPayment()
    }

    class Notification {
        +String notificationID
        +String message
        +User recipient
        +sendNotification()
    }

    User "1" --> "many" Appointment : books
    Appointment "1" --> "1" Service : is_for
    Appointment "1" --> "1" Payment : has
    Appointment "1" --> "many" Notification : triggers
    Notification "1" --> "1" User : sent_to
```