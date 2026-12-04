[12/4/2026 10:24 PM] 𝘼𝙢𝙞𝙧 𝙖𝙗𝙗𝙖𝙨 | 𝙂𝙝: 02 – Process View | نمای فرایندی سیستم

Project: NEXORA – Smart Gym Management System
Document Type: Software Architecture – 4+1 View Model
View: Process View
Version: 1.0
Status: Proposed – Pending Team and Instructor Review

---

1. Introduction | مقدمه

فارسی

نمای فرایندی (Process View) یکی از چهار نمای اصلی مدل معماری 4+1 است. این نما جنبه‌های پویای سیستم NEXORA را هنگام اجرا بررسی می‌کند و نحوه تعامل اجزای فعال سیستم را مشخص می‌سازد.

تمرکز اصلی این نما بر فرایندهای اجرایی، فعالیت‌های هم‌زمان، ارتباط میان فرایندها، عملکرد سیستم و مدیریت خطاها است.

این نما کمک می‌کند تا رفتار سیستم در شرایط مختلف اجرا، از جمله درخواست‌های هم‌زمان کاربران، به‌درستی تحلیل و طراحی شود.

English

The Process View is one of the four main views in the 4+1 architectural model. It describes the dynamic aspects of the NEXORA system at runtime and identifies how active components interact.

Its primary focus includes runtime processes, concurrency, inter-process communication, system performance, and fault tolerance.

---

2. Purpose | اهداف

The main objectives of the Process View are:

- Identify the main runtime processes.
- Describe interactions between active system components.
- Analyze concurrent user requests.
- Identify communication mechanisms.
- Consider system responsiveness and performance.
- Define considerations for fault isolation and reliability.

اهداف اصلی این نما عبارت‌اند از:

- شناسایی فرایندهای اصلی هنگام اجرای سیستم.
- تشریح تعامل میان اجزای فعال.
- بررسی درخواست‌های هم‌زمان کاربران.
- شناسایی روش‌های ارتباطی میان فرایندها.
- توجه به سرعت پاسخ‌گویی و عملکرد سیستم.
- بررسی مدیریت خطا و قابلیت اطمینان.

---

3. Main Runtime Processes | فرایندهای اصلی زمان اجرا

The following processes represent the proposed runtime responsibilities of NEXORA.

3.1 Authentication Process

Description:

Handles user login, authentication, and access verification.

Main responsibilities:

- Receive authentication requests.
- Validate user credentials.
- Identify the user's role.
- Provide access according to permissions.

3.2 User Management Process

Description:

Handles user-related operations and profile management.

Main responsibilities:

- Process user registration and profile updates.
- Retrieve user information.
- Manage role-related information.

3.3 Membership Management Process

Description:

Handles membership-related operations.

Main responsibilities:

- Register memberships.
- Retrieve membership information.
- Monitor membership status.
- Handle membership updates.

3.4 Payment Processing

Description:

Handles payment-related operations and payment records.

Main responsibilities:

- Receive payment requests.
- Process payment information.
- Record transaction results.
- Update payment status.

3.5 Workout Management Process

Description:

Handles workout plans and exercise-related operations.

Main responsibilities:

- Create workout plans.
- Assign plans to athletes.
- Retrieve workout information.
- Record workout activities.

3.6 Nutrition Management Process

Description:

Handles nutrition plans and related information.

Main responsibilities:

- Create nutrition plans.
- Assign plans to athletes.
- Retrieve nutrition information.
- Update nutrition plans.

3.7 Reporting Process

Description:

Handles the generation and retrieval of management reports.

Main responsibilities:

- Retrieve relevant system information.
- Process management data.
- Generate reports for authorized users.

---

4. Runtime Interactions | تعاملات زمان اجرا

The main runtime interactions are described below.

Interaction| Description
User → Authentication| Sends login credentials for verification.
Authentication → User Management| Retrieves user identity and role information.
User → Membership Management| Requests membership-related operations.
Membership → Payment| Initiates or verifies payment-related operations.
[12/4/2026 10:24 PM] 𝘼𝙢𝙞𝙧 𝙖𝙗𝙗𝙖𝙨 | 𝙂𝙝: Trainer → Workout Management| Creates and assigns workout plans.
Athlete → Workout Management| Retrieves assigned workout plans and records activities.
Trainer → Nutrition Management| Creates and manages nutrition plans.
Athlete → Nutrition Management| Retrieves assigned nutrition plans.
Gym Manager → Reporting| Requests management reports.

These interactions describe logical runtime responsibilities and do not prescribe a specific implementation technology.

---

5. Concurrency and Synchronization | هم‌زمانی و هماهنگ‌سازی

فارسی

NEXORA may receive multiple requests from different users at the same time.

For example:

- A gym manager may register a new athlete.
- A trainer may update a workout plan.
- An athlete may retrieve an assigned training program.
- Another user may submit a payment request.

The system should handle concurrent operations without causing inconsistent data or unauthorized access.

Important considerations include:

- Managing simultaneous requests.
- Protecting shared data.
- Maintaining data consistency.
- Preventing conflicting updates.
- Coordinating dependent operations.

English

NEXORA may handle multiple concurrent requests from gym managers, trainers, and athletes.

The system should consider:

- Simultaneous request handling.
- Shared resource management.
- Data consistency.
- Conflict prevention.
- Coordination of dependent operations.

The actual synchronization mechanisms will depend on the selected implementation architecture.

---

6. Inter-Process Communication | ارتباط میان فرایندها

The Process View considers how active components exchange information.

Potential communication mechanisms include:

- Direct function or service calls.
- Application programming interfaces (APIs).
- Events and message queues, if required.
- Remote Procedure Calls (RPC), if required.

The final communication mechanism will be determined according to the project's implementation technology and architecture decisions.

---

7. Performance and Responsiveness | عملکرد و سرعت پاسخ‌گویی

The system should consider the following performance requirements:

1. Provide timely responses to user requests.
2. Handle simultaneous user activities.
3. Avoid unnecessary processing operations.
4. Maintain efficient database interactions.
5. Support reliable execution of membership and payment operations.
6. Generate reports without unnecessarily affecting other system activities.

Specific performance targets will be defined during requirements validation and testing.

---

8. Fault Tolerance and Reliability | مدیریت خطا و قابلیت اطمینان

The system should consider appropriate handling of runtime failures.

Important scenarios include:

- Invalid authentication requests.
- Failed payment operations.
- Database connection failures.
- Interrupted user requests.
- Conflicting data updates.
- Unexpected application errors.

The system should provide appropriate error handling and preserve data consistency, especially during payment and membership operations.

---

9. Scope and Limitations | محدوده و محدودیت‌ها

The Process View focuses on:

- Runtime processes.
- Concurrent activities.
- Process interactions.
- Communication mechanisms.
- Runtime performance.
- Fault tolerance and reliability.

The following concerns are outside its primary scope:

- Source code organization and packaging.
- Physical hardware configurations.
- Detailed class structures.
- Complete user interface designs.

These concerns are addressed by the other architectural views.

---

10. Related Architecture Artifacts | مستندات مرتبط

Artifact| Relationship
Logical View| Defines the entities and responsibilities involved in runtime operations.
Development View| Describes the software modules implementing these processes.
Physical View| Describes the infrastructure where the processes execute.
Use Case View| Provides scenarios demonstrating interactions between architectural components.
Sequence Diagrams| Illustrate the order of runtime interactions.
Activity Diagrams| Illustrate the flow of activities and decisions.

---

11. References | منابع
[12/4/2026 10:24 PM] 𝘼𝙢𝙞𝙧 𝙖𝙗𝙗𝙖𝙨 | 𝙂𝙝: -
- NEXORA – Smart Gym Management System.
- NEXORA Project Requirements.

Document Status: Proposed – Pending Team and Instructor Review.

Project: NEXORA – Smart Gym Management System
