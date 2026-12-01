<h1 align="center">🎬 BlockBuster Ticket Booking</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java_7-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 7" />
  <img src="https://img.shields.io/badge/Java_EE_7-005C9E?style=for-the-badge&logo=eclipse-ee4j&logoColor=white" alt="Java EE" />
  <img src="https://img.shields.io/badge/Hibernate_4-59666C?style=for-the-badge&logo=hibernate&logoColor=white" alt="Hibernate" />
  <img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Bootstrap_4-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/PayHere-FF0000?style=for-the-badge" alt="PayHere" />
</p>

<p align="center">
  <strong>BlockBuster</strong> is a cinema ticket booking platform where users can browse movies, reserve seats, and receive PDF tickets via email. It features a comprehensive administrative dashboard for complete cinema management.
</p>

> ⚠️ **Security & Architecture Note:** This project was built for educational purposes to explore Java EE patterns. It is **not production-ready**. Authentication uses plaintext password storage, and payment verification is incomplete (the callback does not verify the payment amount against the booking total or update booking statuses). See the *Known Limitations* section for details.

---

## 📖 Overview

**BlockBuster** is a classic monolithic MVC-style Java EE web application. It provides a booking experience by integrating seat availability tracking, a 45-minute inventory lock system, payment processing via PayHere, and asynchronous email delivery of PDF tickets. 

The backend is powered by Java Servlets and Hibernate ORM mapping to a MySQL database, while the frontend is a responsive Bootstrap interface enhanced with JavaScript AJAX calls.

## ✨ Key Features

### 🍿 Customer Experience
- **Authentication:** Registration with email verification codes, login, and password recovery. *(Note: Session filters check for the presence of a session attribute only; they do not enforce role-based authorization).*
- **Movie Discovery:** Browse by category, view showtimes, and check seat availability.
- **Inventory Lock (45-Minute Expiry):** Adding tickets immediately increments `soldCount`. Expired reservations are released through request-triggered validation when users access the cart or add tickets for the relevant showtime. When an expired item is found via `AddToCart`, the old cart row is deleted, a new row is created with the newly requested quantity, and the timer resets. *(Note: The previously reserved seat quantity is not explicitly restored to the inventory during this process).* There is no background cleanup job, so abandoned reservations may continue locking seats until a qualifying request triggers validation.
- **Checkout & Payments:** Integrated PayHere Hosted Checkout to process customer payments through an external payment gateway.
- **Ticketing (Educational Implementation):** Upon successful payment validation, the system generates an A5 PDF ticket and triggers email delivery via Gmail SMTP. *(Note: This flow does not update the booking status to CONFIRMED).*

### 🎟️ Administration
- **Dashboard Statistics:** Revenue, bookings, ticket sales, and top customers (rendered with Chart.js upon page load).
- **Cinema Management:** Full CRUD operations for movies, actors, directors, genres, cities, cinemas, halls, and showtimes.
- **User Management:** View user lists and manage movie statuses.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Backend** | Java 7 (source target), Java EE 7, Servlets 3.1, Hibernate 4.3, C3P0, EHCache |
| **Frontend** | HTML5, CSS3, JavaScript (jQuery 3.3), Bootstrap 4.1, Chart.js |
| **Database** | MySQL 8.0 |
| **PDF & Email** | OpenPDF 1.3, JavaMail API (Gmail SMTP) |
| **Payments** | PayHere Hosted Checkout |
| **Server** | GlassFish 5 (JDK 8 runtime) |

## 📸 System Showcase

| Storefront Home | Movie & Showtimes | Checkout |
| :---: | :---: | :---: |
| <img src="assets/dashboard.png" alt="Home"> | <img src="assets/single-movie-with-overview-page.png" alt="Movie Details"> | <img src="assets/checkout-page.png" alt="Checkout"> |

| Admin Dashboard | Ticket Generation |
| :---: | :---: |
| <img src="assets/admin-dashboard.png" alt="Admin Panel"> | <img src="assets/movie-buy-ticket-page.png" alt="Ticket"> |

## 🔄 Booking & Payment Lifecycle

Here is how the system currently manages bookings and payments:

1. **Inventory Lock (45-Minute Expiry Check):** When a user adds a ticket to their cart, the system **immediately increments the `soldCount`** in the database. Cart items are associated with a reservation timestamp. 
2. **Checkout Initiation:** Upon proceeding to checkout, the cart is converted into a `Pending` Booking, and the user is redirected to the PayHere payment gateway. *(Note: The checkout servlet does not perform expiry checks; it processes all items currently in the cart).*
3. **Payment Notification:** PayHere sends a server-to-server payment notification to the `/VerifyPayments` endpoint, independently of the customer's browser redirect.
4. **Payment Verification (Current Implementation):** The application validates the PayHere MD5 signature hash and checks whether the payment status code equals `2` (Success). It then generates a PDF ticket and triggers email delivery. This implementation does not independently verify the payment amount against the booking total or update the booking status to `CONFIRMED`.

### ⚠️ Cart Expiry & Cleanup Behavior
Because there is no scheduled background job, expired carts are only cleaned up when a user triggers a specific action. Here is the exact breakdown of what triggers the 45-minute expiry check:

| User Action | Triggers Expiry Check? | Behavior |
| :--- | :--- | :--- |
| **Open Cart Page** (`LoadCartItems`) | ✅ Yes | Loops through all logged-in user cart items. Deletes any expired items. *(Does not restore `soldCount`).* |
| **Add Ticket to Cart** (`AddToCart`) | ✅ Partial | Checks only the specific showtime item. If expired, deletes the old row and creates a new one with the newly requested quantity and a reset timer. |
| **Proceed to Checkout** (`CheckOut`) | ❌ No | Does **not** check expiry. Processes whatever is left in the cart, even if items are over 45 minutes old. |
| **PayHere Callback** (`VerifyPayments`) | ❌ No | Does not check cart expiry. |

**Architecture Flow Diagram:**
<p align="center">
  <img src="assets/architecture-flow.png" width="80%" alt="Booking and Payment Flow">
</p>

## 🗄️ Database Schema

The application uses a robust relational database (`block_buster`) mapped via Hibernate. 

**Key Relationships:**
- **Users & Auth:** `User`, `Admin`, `Address` (One-to-Many from User).
- **Cinema Structure:** `City` → `Cinema` → `Hall` (Hierarchical).
- **Movie Data:** `Movie` (Many-to-Many with `Actors`, `Directors`, `Genre`).
- **Booking & Ticketing:** Relationships between showtimes, bookings, tickets, and cart items support seat reservations and booking history.

**Entity-Relationship Diagram:**
*(Note: The ER diagram is split into two parts)*
<p align="center">
  <img src="assets/er-diagram-left.png" width="48%" alt="ER Diagram Left">
  <img src="assets/er-diagram-right.png" width="48%" alt="ER Diagram Right">
</p>

## 🏗️ System Architecture

The system follows a **classic monolithic MVC architecture**:

1. **Presentation Layer:** Static HTML/CSS/JS pages interacting with Servlets via AJAX. Uses Bootstrap for responsive design.
2. **Controller Layer (Servlets):** Processes HTTP requests, manages sessions (using `HttpSession`), and uses `Gson` to return JSON responses. `SignInCheckFilter` and `AdminSessionFilter` verify the presence of a session attribute, but they do not enforce role-based access control on endpoints.
3. **Persistence Layer (Hibernate):** `HibernateUtil` manages the SessionFactory. Hibernate transactions manage checkout updates. Database-level locking for concurrent reservations is a known limitation.
4. **External Services:** Integration with PayHere (payments) and Gmail SMTP (email delivery).

## ⚙️ Setup & Installation

### Prerequisites
- **JDK 8** (Required to run the GlassFish 5 server).
- **Project Target:** The source and target levels in `project.properties` are explicitly set to `1.7`.
- **GlassFish 5** (Deployed via NetBeans using a JDK 8 environment).
- **MySQL Server 8.0**.
- **NetBeans IDE** (with Java EE support).

### 1. Database Setup
1. Create a MySQL database named `block_buster`.
2. Import the SQL file provided in the `database/` folder of this repository to generate the schema.
3. Configure the database connection settings.

### 2. Application Configuration
> ⚠️ **Security Warning:** Never commit real database passwords, Gmail SMTP credentials, or PayHere merchant secrets to a public repository. Use placeholders and configure them locally.
1. Open `src/java/hibernate.cfg.xml` and update the database username and password placeholders.
2. Configure the PayHere merchant credentials (Merchant ID and Secret) in the payment processing servlet.
3. Update the Gmail SMTP credentials in `model/Mail.java` to enable ticket delivery.

### 3. Deployment
1. Open the project in NetBeans.
2. Ensure your NetBeans IDE is configured with JDK 8 (required for GlassFish 5) while the project compiles with a 1.7 source/target level.
3. Build the WAR artifact.
4. Deploy the application to GlassFish.
5. Access the application through the configured server URL.

## 🚀 Known Limitations & Future Enhancements

*(Note: This project was built to explore Java EE enterprise patterns. The following improvements are identified for production readiness).*
- [ ] **Critical Security:** Implement BCrypt password hashing and a secure reset token flow (currently uses plaintext and emails the actual password).
- [ ] **Critical Payment Verification:** The `/VerifyPayments` endpoint verifies the MD5 hash and status code but does not verify the callback amount against the booking total or confirm the merchant ID matches. It also fails to update the booking status to `CONFIRMED`.
- [ ] **Critical Inventory Management:** Deleting expired cart items does not decrement the `soldCount`. This means seat inventory is permanently lost until manually corrected in the database. Implement a mechanism to accurately restore the `soldCount` upon cart expiry or deletion.
- [ ] **Concurrency:** The checkout flow checks seat availability but does not use database-level pessimistic/optimistic locking. Concurrent requests for the last seat could result in a race condition.
- [ ] **Background Processing:** Implement a scheduled cron job to automatically expire and clean up abandoned carts and pending bookings. Currently, abandoned cart reservations remain locked until a subsequent request triggers the relevant expiry validation.
- [ ] **Security:** Add CSRF protection and robust role-based endpoint authorization (current filters only check login status).
- [ ] **Testing:** Add JUnit, Mockito, and integration tests for the booking pipeline.
- [ ] **Dependencies:** Upgrade from legacy Java 7 / Java EE 7 / Hibernate 4 to modern Java 17 / Jakarta EE 10 / Hibernate 6 and a compatible application server.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)