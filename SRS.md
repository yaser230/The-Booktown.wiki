# Software Requirement Specifications

## Table of Contents
1. [Introduction](#introduction)
2. [Stakeholders](#stakeholders)
3. [Functional Requirement](#functional-requirement)
    - [Product Features](#product-features)
    - [User Classes and Characteristics](#user-classes-and-characteristics)
4. [Quality Attributes](#quality-attributes)
5. [System Constraints](#system-constrains)
6. [Non-Functional Requirements](#non-functional-requirements)
    - [Performance](#performance)
    - [Security](#security)
    - [Usability](#usability)
7. [Revision History](#revision-history)

## Introduction <a name="introduction"></a>

The Online Bookstore is a modern web-based platform aimed at simplifying the process of purchasing and managing books. It offers users an extensive selection of books, robust search functionality, secure checkout processes, and efficient order management. With an intuitive user interface and strong backend database integration, the Online Bookstore ensures a seamless and enjoyable shopping experience for book enthusiasts.

## Stakeholders <a name="stakeholders"></a>

- **Bookstore Customers:** Users who visit the site to purchase books.
- **Administrators:** Individuals responsible for managing the Online Bookstore platform.
- **Developers:** Team members involved in the development and maintenance of the Online Bookstore.
- **Third-party Suppliers:** Entities providing books and other resources for the bookstore.

## Use case Diagram <a name="stakeholders"></a>
![Untitled Diagram](https://github.com/yaser230/The-Booktown/assets/163129156/1e85d201-b993-404f-a786-5e54c6352f9f)

## Use cases Discription <a name="stakeholders"></a>
| Entity | Interaction with the System |
|--------|-----------------------------|
| Users | Access the Online Bookstore to browse, search, register, log in, purchase, and download books. |
| Administrators | Manage the Online Bookstore, including user accounts, book inventory, and sales data. |
| Payment Gateway | Handles payment transactions for book purchases. |
| Book Database | Source of the book information which is used for browsing and searching by the users. |
| Shipping Service | Manages the delivery of physical books to the users after purchase. |

| Actor | Use Case | Description |
|-------|----------|-------------|
| User | Browse Books | Users can look through the book catalog without logging in. |
| User | Buy Book | Registered users can purchase a book. Requires login. |
| User | Download Book | Users can download a digital copy of the book after purchase. This is an extension of the 'Buy Book' use case. |
| User | Login / Register | Users must create an account or log in to access personal features. |
| User | View History | Registered users can view their past activities and purchases. This is an extension of the 'Login / Register' use case. |
| Admin | Upload New Book | Admins can add new book listings to the bookstore's catalog. |
| Admin | View Sales History | Admins can review the history of book sales to analyze performance. |
| Admin | Add New Publisher | Admins have the ability to add new book publishers to the system. |

## Functional Requirement <a name="functional-requirement"></a>

- **User Registration and Authentication:** Users can create accounts and securely log in using hashed passwords.
- **Browse Books by Category:** Users can easily explore books categorized by genres and topics.
- **Search Books by Title, Author, or Category:** Comprehensive search functionality enables users to find specific books swiftly.
- **Add Books to Cart:** Users can add desired books to their shopping cart for later purchase.
- **Manage Cart:** Users can view and manage the contents of their shopping cart effortlessly.
- **Checkout Process:** Seamless checkout experience with provision for shipping and payment information.
- **View Order History:** Users can access their order history for reference and tracking.
- **Admin Panel:** Administrative privileges allow managing books, users, and orders efficiently.

## Quality Attributes <a name="quality-attributes"></a>
### Usability <a name="usability"></a>

- **Intuitive User Interface:** The system interface is designed to be user-friendly, allowing users to navigate through the website easily.
- **Clear Feedback:** Users receive clear feedback on their actions, such as successful logins, adding items to the cart, and completing purchases.
- **Accessible Design:** The platform adheres to accessibility standards, ensuring that users with disabilities can effectively use the system.

### Reliability 

- **System Availability:** The system ensures high availability, minimizing downtime and ensuring users can access the platform whenever needed.
- **Data Integrity:** Robust mechanisms are in place to maintain the integrity of user data, preventing data loss or corruption.
- **Error Handling:** The system effectively handles errors, providing informative error messages to users and logging errors for administrative review.

### Scalability 

- **Scalable Architecture:** The system architecture is designed to be scalable, allowing it to accommodate an increasing number of users and transactions without compromising performance.
- **Load Balancing:** Load balancing mechanisms are implemented to distribute incoming traffic evenly across multiple servers, ensuring optimal

## System Constrains <a name="system-constrains"></a>

- **Technology Stack:** The system is built using specific technologies and frameworks, which may include but are not limited to:
  - Frontend: HTML, CSS, JavaScript, React.js
  - Backend: Node.js, Express.js, MongoDB
  - Database: MongoDB or other specified database management systems
  - Hosting: AWS, Azure, or other specified cloud platforms
- **Browser Compatibility:** The system is compatible with modern web browsers such as Google Chrome, Mozilla Firefox, Safari, and Microsoft Edge, with graceful degradation for older browser versions.
- **Third-party Services:**

### User Classes and Characteristics <a name="user-classes-and-characteristics"></a>

- **Guest:** Visitors who browse the site without logging in.
- **Registered User:** Individuals who have created accounts on the platform.
- **Admin:** Users with administrative privileges for managing system operations.

## System Features <a name="system-features"></a>

### User Registration and Authentication <a name="user-registration-and-authentication"></a>

- Users can register by providing necessary information.
- Secure authentication through hashed passwords ensures data protection.

### Browsing and Searching <a name="browsing-and-searching"></a>

- Users can explore books categorized by genres.
- Advanced search functionality allows searching by title, author, or category.

### Shopping Cart <a name="shopping-cart"></a>

- Users can add, view, and manage items in their shopping cart effortlessly.

### Checkout Process <a name="checkout-process"></a>

- Users can seamlessly proceed through the checkout process, providing shipping and payment information.
- Order confirmation step ensures accuracy before finalizing the purchase.

### Order Management <a name="order-management"></a>

- Users can access their order history for tracking purposes.
- Admins have access to all orders for efficient management.

### Admin Panel <a name="admin-panel"></a>

- Admins can add, edit, and delete books from the system.
- User account management and order handling functionalities are available to admins.

## Non-Functional Requirements <a name="non-functional-requirements"></a>

### Performance <a name="performance"></a>

- The system is designed to efficiently handle concurrent user requests.
- Minimal response times for actions ensure a smooth user experience.

### Security <a name="security"></a>

- User passwords are securely hashed and stored to safeguard user data.
- Proper management of user sessions prevents unauthorized access.


 