## CS 255: Reflection

### DriverPass Project Summary
The client was DriverPass, a driving school looking to reduce the 65% failure rate among students taking their DMV road exam. They needed a cloud-based, three-tier web platform combining online classes and practice exams with automated 2-hour behind-the-wheel lesson scheduling across 10 vehicles and 10 instructors, plus package registration, payments, and DMV regulatory update notifications.

### What did you do particularly well?
I kept the design consistent from start to finish. Every actor, workflow, and entity stayed aligned across the Business Requirements Document, all five UML diagrams (Use Case, Activity, Sequence, and Class), and the Technical Requirements section—including key safeguards like `AuditLog` tracking, `isOperational` vehicle checks, and role-based access control across all five `User` subclasses.

### What is one part you would revise and improve?
If I revised one area, I would expand the scheduling design to support dynamic vehicle sharing and drive-time buffers between consecutive lessons. Right now, the model assumes a fixed 1-to-1 instructor-to-vehicle pairing and rigid 2-hour blocks, which works for Phase 1 but would be limiting as the school grows.

### How did you interpret and implement the user's needs? Why does that matter?
I mapped each stakeholder's day-to-day tasks directly into UML actors, swimlane activity flows, and domain classes—for example, giving students and secretaries fast self-service booking, instructors mobile-friendly `LessonNote` submission, and the IT officer manual review for `DMVUpdate` notices. Focusing on user needs early prevents building unnecessary features and ensures the finished system actually solves the client's real workflow bottlenecks.

### How do you approach designing software going forward?
I now start by gathering clear functional and nonfunctional requirements before making technical choices. In future projects, I will continue using visual modeling (DFDs, UML diagrams, and sequence flows) alongside early risk and security planning (such as RBAC, encryption, and audit logging) so requirements translate cleanly into maintainable architecture.
