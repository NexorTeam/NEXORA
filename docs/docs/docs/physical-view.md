[12/4/2026 10:37 PM] 𝘼𝙢𝙞𝙧 𝙖𝙗𝙗𝙖𝙨 | 𝙂𝙝: 04 – Physical View | نمای فیزیکی سیستم

Project: NEXORA – Smart Gym Management System
Document Type: Software Architecture – 4+1 View Model
View: Physical View
Version: 1.0
Status: Proposed – Pending Team and Instructor Review

---

1. Introduction | مقدمه

فارسی

نمای فیزیکی (Physical View) یکی از چهار نمای اصلی مدل معماری 4+1 است. این نما نحوه توزیع و استقرار اجزای نرم‌افزاری NEXORA روی منابع محاسباتی و زیرساخت فیزیکی را توصیف می‌کند.

این نما مشخص می‌کند که نرم‌افزار روی چه گره‌هایی (Nodes) اجرا می‌شود، اجزای نرم‌افزاری چگونه روی منابع سخت‌افزاری قرار می‌گیرند و ارتباطات شبکه‌ای میان این گره‌ها چگونه برقرار می‌شود.

هدف اصلی آن، فراهم‌کردن دیدی از زیرساخت موردنیاز برای نصب، اجرا، دسترس‌پذیری و توسعه‌پذیری سیستم است.

English

The Physical View is one of the four main views in the 4+1 architectural model. It describes how the NEXORA software system is distributed across physical computing resources.

It identifies deployment nodes, hardware constraints, communication links, and the mapping of software artifacts to infrastructure components.

Its purpose is to support deployment planning, availability, performance, load balancing, and scalability.

---

2. Purpose | اهداف

The main objectives of the Physical View are:

- Identify the physical or virtual deployment nodes.
- Describe the deployment of software components.
- Define communication paths between nodes.
- Identify infrastructure requirements.
- Consider system availability and reliability.
- Support future scalability and load distribution.

اهداف اصلی این نما عبارت‌اند از:

- شناسایی گره‌های فیزیکی یا مجازی استقرار سیستم.
- مشخص‌کردن محل اجرای اجزای نرم‌افزاری.
- تشریح مسیرهای ارتباطی میان گره‌ها.
- شناسایی نیازمندی‌های زیرساختی.
- بررسی دسترس‌پذیری و قابلیت اطمینان سیستم.
- فراهم‌کردن امکان توسعه و توزیع بار در آینده.

---

3. Deployment Nodes | گره‌های استقرار

The following nodes represent a proposed deployment model for NEXORA.

3.1 Client Device

Description:

A device used by gym managers, trainers, or athletes to access NEXORA.

Examples:

- Desktop computers.
- Laptops.
- Smartphones.
- Tablets.

Responsibilities:

- Display the user interface.
- Send user requests.
- Receive and display system responses.

3.2 Application Server

Description:

The server responsible for executing the application's main business operations.

Responsibilities:

- Handle application requests.
- Execute business logic.
- Process authentication and authorization.
- Coordinate application services.
- Communicate with the database.

3.3 Database Server

Description:

The infrastructure component responsible for persistent data storage.

Responsibilities:

- Store user information.
- Store athlete and trainer records.
- Store membership information.
- Store workout and nutrition plans.
- Store payment records.
- Provide data retrieval and update operations.

3.4 External Services (Optional)

Description:

External services that may be integrated with NEXORA when required.

Possible examples:

- Online payment gateways.
- Notification services.
- External authentication providers.

These integrations are optional and depend on the final project requirements.

---

4. Deployment Architecture | معماری استقرار

The proposed deployment structure consists of three primary nodes:

1. Client Device
2. Application Server
3. Database Server

The client sends requests to the application server. The application server processes these requests and communicates with the database server when data access is required.

External services may be connected to the application server when necessary.

Communication Flow:

Client Device → Application Server → Database Server

Application Server ↔ Optional External Services

---

5. Hardware and Infrastructure Considerations | ملاحظات سخت‌افزاری و زیرساختی

The physical infrastructure should consider the following requirements:

5.1 Client Devices

- Support for accessing the application.
- Suitable display and input capabilities.
- Network connectivity.
- Compatibility with the selected application interface.

5.2 Application Server
[12/4/2026 10:37 PM] 𝘼𝙢𝙞𝙧 𝙖𝙗𝙗𝙖𝙨 | 𝙂𝙝: - Sufficient processing capacity.
- Adequate memory.
- Reliable network connectivity.
- Support for the selected application runtime.
- Ability to handle concurrent requests.

5.3 Database Server

- Adequate storage capacity.
- Reliable data persistence.
- Database backup support.
- Secure access.
- Efficient data retrieval and updates.

Specific hardware specifications will be determined according to deployment requirements and the selected technologies.

---

6. Network Topology and Communication | توپولوژی شبکه و ارتباطات

The proposed deployment model uses network communication between clients, the application server, and the database server.

Important considerations include:

- Secure communication between clients and the application server.
- Controlled access to the database server.
- Appropriate network configuration.
- Protection of sensitive information during transmission.
- Reliable communication between infrastructure components.

The database server should not be directly exposed to public client access.

---

7. Availability and Reliability | دسترس‌پذیری و قابلیت اطمینان

The deployment architecture should consider the following:

1. Regular database backups.
2. Protection against unauthorized infrastructure access.
3. Monitoring of application availability.
4. Recovery procedures in case of failure.
5. Reliable storage of important information.
6. Appropriate handling of network interruptions.

High availability and redundant deployment may be considered in future versions if required by the system's scale.

---

8. Scalability and Load Distribution | مقیاس‌پذیری و توزیع بار

As the number of users increases, the infrastructure should support future expansion.

Possible improvements include:

- Increasing application server resources.
- Increasing database storage and processing capacity.
- Separating application and database workloads.
- Using load balancing when multiple application servers are deployed.
- Introducing additional infrastructure nodes when required.

These improvements are architectural possibilities and are not assumed to be implemented in the current project.

---

9. Deployment Security | امنیت استقرار

Security considerations include:

- Restricting administrative access to infrastructure.
- Using secure communication protocols.
- Protecting database credentials.
- Limiting direct database access.
- Maintaining regular backups.
- Applying appropriate access control policies.

---

10. Scope and Limitations | محدوده و محدودیت‌ها

The Physical View focuses on:

- Physical and virtual deployment nodes.
- Hardware and infrastructure constraints.
- Deployment of software artifacts.
- Network topology and communication paths.
- Availability and reliability.
- Scalability and load distribution.

The following concerns are outside its primary scope:

- Detailed class structures.
- Source code organization.
- Business logic implementation.
- Detailed runtime process synchronization.

These concerns are addressed by the other architectural views.

---

11. Related Architecture Artifacts | مستندات مرتبط

Artifact| Purpose
Logical View| Describes domain entities and their relationships.
Process View| Describes runtime processes and interactions.
Development View| Describes software modules and source code organization.
Use Case View| Connects the architectural views through representative scenarios.
Deployment Diagram| Illustrates deployment nodes and communication links.
Component Diagram| Describes software components and their dependencies.

---

12. References | منابع

- Instructor-provided reference: 4+1 Architectural View Model.
- NEXORA – Smart Gym Management System.
- NEXORA Project Requirements.

Document Status: Proposed – Pending Team and Instructor Review.

Project: NEXORA – Smart Gym Management System
