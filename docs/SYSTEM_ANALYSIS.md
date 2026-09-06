# Autism Guide — System Analysis

## 1. Project Overview

**Autism Guide** is an Arabic RTL knowledge platform focused on autism and learning difficulties.

The platform is intended to organize specialized educational and professional content in a structured, searchable, and easily accessible way for families, educators, and specialists.

The project originates from a practical problem: valuable information currently exists across many PDF files, documents, images, notes, and training materials, making it difficult to organize, locate, maintain, and share.

Autism Guide will transform this scattered content into a centralized digital knowledge platform.

The project will be fully analyzed and designed before implementation begins.

---

## 2. Problem Statement

The current content-management approach has several problems:

- Information is distributed across many PDF, Word, image, and other files.
- Finding specific information can be difficult and time-consuming.
- Content classification is inconsistent.
- Related materials are difficult to connect.
- Sharing the correct materials with educators or families is inefficient.
- Updating content requires managing individual files.
- The current static HTML prototype cannot efficiently support a growing knowledge base.

The core problem is therefore not the lack of content.

The primary problem is:

> How to organize, manage, search, maintain, and deliver a growing body of specialized knowledge efficiently.

---

## 3. Project Goals

The main goal is to create a centralized digital knowledge platform for autism and learning difficulties.

The system should:

- Organize content into clear sections and categories.
- Provide structured topic pages.
- Allow users to search for information easily.
- Allow authorized users to create and manage content.
- Support images, documents, PDFs, and other attachments.
- Support content review and publishing workflows.
- Provide user, role, and permission management.
- Provide a clear Arabic RTL interface.
- Work correctly across desktop, tablet, and mobile devices.
- Be maintainable and scalable.
- Provide a backend API that can support multiple clients.
- Allow a future mobile application to use the same backend.
- Be designed so additional languages can be supported in the future if required.

---

## 4. Project Scope

### 4.1 Initial Scope

The planned system includes:

- Public website.
- Autism knowledge section.
- Learning Difficulties knowledge section.
- Categories.
- Topics/articles.
- Tags.
- Search.
- Related content.
- File and media attachments.
- Authentication for administrative users.
- Content management dashboard.
- User management.
- Roles and permissions.
- Content publishing workflow.
- Activity logging.
- Error logging.
- Backend REST API.
- Central database.

### 4.2 Currently Out of Scope

The first version does not require:

- Automated medical diagnosis.
- Automated treatment recommendations.
- Social networking functionality.
- Public chat functionality.
- Online payments.
- A native mobile application.

A mobile application may be introduced later and should reuse the same backend API.

---

## 5. Target Users

The platform is intended primarily for:

- Families.
- Parents and caregivers.
- Educators.
- Teachers.
- Autism specialists.
- Learning-difficulties specialists.
- Content editors.
- System administrators.

---

## 6. User Roles

The initial role model contains three conceptual roles.

### 6.1 Visitor

A Visitor does not require administrative access.

A visitor may:

- Browse public sections.
- Browse categories.
- Read published topics.
- Search public content.
- Access public attachments.
- Navigate between related topics.

### 6.2 Editor

An Editor manages knowledge content.

An editor may:

- Create topics.
- Edit topics.
- Select sections and categories.
- Add tags.
- Add images.
- Add documents and attachments.
- Save topics as drafts.
- Submit content for review.

Exact permissions will be defined later.

### 6.3 Administrator

An Administrator manages the system.

An administrator may:

- Manage users.
- Manage roles.
- Manage permissions.
- Manage sections.
- Manage categories.
- Manage topics.
- Manage files.
- Review content.
- Publish content.
- Archive content.
- Review activity logs.
- Review system/error logs.

### Possible Future Role

A dedicated **Reviewer** role may be introduced if the organization requires scientific or professional review to be separated from system administration.

This is not yet a confirmed requirement.

---

## 7. Knowledge Structure

The core knowledge hierarchy is currently:

    Section
       ↓
    Category
       ↓
    Topic
       ↓
    Tags / Attachments

Example:

    Autism
       ↓
    Communication
       ↓
    Eye Contact
       ↓
    Tags + PDF + Images

Sections and categories should eventually be dynamically managed through the system rather than permanently hard-coded into the frontend.

---

## 8. Main Knowledge Sections

The two confirmed top-level sections are:

### Autism

Possible categories may include:

- Definition
- Diagnosis
- Communication
- Behavior
- Skills
- Sensory Issues
- Intervention

These categories are examples and are not yet considered final.

### Learning Difficulties

Possible categories may include:

- Reading Difficulties
- Writing Difficulties
- Mathematics Difficulties
- Attention and Concentration

These categories are also preliminary.

The final taxonomy will be defined with domain specialists.

---

## 9. Topic Model

A topic represents the primary knowledge unit of the platform.

A conceptual topic may contain:

- Topic ID
- Title
- Summary
- Main content
- Section
- Category
- Author
- Cover image
- Tags
- Attachments
- Publication status
- Created date
- Updated date
- Published date

This is a conceptual model only.

The final database structure must be designed separately.

---

## 10. Content Lifecycle

A proposed publishing workflow is:

    Draft
      ↓
    Pending Review
      ↓
    Published
      ↓
    Archived

### Draft

The content is still being created or edited.

### Pending Review

The content is ready for review.

### Published

The content is visible to its intended audience.

### Archived

The content is retained but is no longer actively published.

This workflow is proposed and must be validated against the organization's real content-management process before implementation.

---

## 11. Search

Search is a core feature of the platform.

Users should eventually be able to search across:

- Topic titles.
- Summaries.
- Main content.
- Tags or keywords.

Possible future search filters include:

- Section.
- Category.
- Content type.

Advanced search behavior will be designed in a later phase.

---

## 12. Tags

Tags provide an additional method of organizing and connecting content.

Example:

Topic:

> Eye Contact in Children with Autism

Possible tags:

- Communication
- Eye Contact
- Social Interaction
- Children
- Training

Tags should complement categories rather than replace them.

---

## 13. Related Content

The system should eventually be able to display related topics.

For example:

    Eye Contact
       ↓
    Related Topics
       ├── Non-verbal Communication
       ├── Social Interaction
       └── Communication Training

The exact mechanism for determining related content will be designed later.

---

## 14. File and Media Management

Topics may contain attachments such as:

- PDF documents.
- Images.
- Worksheets.
- Training materials.
- Other approved document formats.

Conceptually:

    Topic
      ├── Images
      ├── PDF
      ├── Worksheet
      └── Other Attachments

The physical file-storage strategy has not yet been selected.

Possible options include:

- Local server storage.
- Cloud object storage.
- Another managed file-storage solution.

This decision will be made during architecture design.

---

## 15. Public Application

The public-facing application will provide access to the knowledge base.

Initial conceptual pages include:

- Home.
- Autism.
- Learning Difficulties.
- Category.
- Topic list.
- Topic details.
- Search results.
- Login.

The final page structure will be defined during UI/UX analysis.

---

## 16. Home Page

The home page should provide a simple entry point into the knowledge platform.

Conceptually it may contain:

    Header
       ├── Logo
       ├── Home
       ├── Autism
       ├── Learning Difficulties
       ├── Search
       └── Login

    Main
       ├── Introduction
       ├── Autism Card
       └── Learning Difficulties Card

    Footer

The exact design is not finalized.

---

## 17. Admin Dashboard

The administration system is responsible for managing the platform.

Conceptual dashboard areas include:

    Dashboard
       ├── Overview
       ├── Content
       │    ├── Topics
       │    ├── Sections
       │    ├── Categories
       │    └── Tags
       │
       ├── Media
       │    ├── Images
       │    └── Documents
       │
       ├── Users
       ├── Roles
       ├── Permissions
       └── Logs

Possible dashboard statistics include:

- Total topics.
- Published topics.
- Draft topics.
- Topics awaiting review.
- User count.
- Recent content changes.
- Recent activity.

These are preliminary requirements.

---

## 18. Visitor User Flow

A typical visitor journey may be:

    Home
      ↓
    Autism
      ↓
    Communication
      ↓
    Eye Contact
      ↓
    Read Topic
      ↓
    Open Attachment
      ↓
    Related Topic

Another path may start directly from search.

---

## 19. Editor User Flow

A typical editor workflow may be:

    Login
      ↓
    Dashboard
      ↓
    Topics
      ↓
    New Topic
      ↓
    Select Section
      ↓
    Select Category
      ↓
    Enter Content
      ↓
    Add Tags
      ↓
    Add Media / Attachments
      ↓
    Save Draft
      ↓
    Submit for Review

This workflow must be validated before implementation.

---

## 20. Administrator User Flow

A possible publishing workflow is:

    Login
      ↓
    Dashboard
      ↓
    Pending Content
      ↓
    Review Topic
      ↓
    Approve / Return for Editing
      ↓
    Publish

The final review process has not yet been decided.

---

## 21. High-Level System Architecture

The intended architecture separates clients from the central backend.

Conceptually:

    Public Web Application
              │
              │
    Admin Application
              │
              │
    Future Mobile Application
              │
              ▼
         Backend API
              │
       ┌──────┴──────┐
       │             │
    Database     File Storage

All clients should access business data through the backend API.

The mobile application should not require a separate backend.

---

## 22. Architecture Approach

The current preferred architecture is a **Modular Monolith**.

Microservices are not currently justified by the project's requirements.

The goal is to maintain:

- Clear module boundaries.
- Separation of responsibilities.
- Maintainability.
- Testability.
- Reasonable scalability.
- Low unnecessary complexity.

The final architecture will be documented separately before implementation.

---

## 23. Backend Direction

The current preferred backend technology is:

- C#
- ASP.NET Core Web API
- REST API

This direction is based on existing project experience, but detailed backend architecture must still be designed before implementation.

Possible conceptual backend modules include:

- Authentication.
- Users.
- Roles.
- Permissions.
- Content.
- Media.
- Search.
- Logs.

---

## 24. Database Direction

The current preferred relational database is:

- SQL Server

A preliminary logical grouping may be:

### Authentication / Authorization

- Users
- Roles
- Permissions
- UserRoles
- RolePermissions

### Content

- Sections
- Categories
- Topics
- Tags
- TopicTags
- TopicAttachments

### Media

- Files

### Logging

- ActivityLogs
- ErrorLogs

These are conceptual entities only.

They must NOT be treated as the final database schema.

Database normalization, relationships, constraints, indexing, localization strategy, auditing, and deletion behavior must be analyzed separately.

---

## 25. API Direction

A conceptual API may eventually expose resources such as:

    /api/auth
    /api/users
    /api/roles
    /api/permissions
    /api/sections
    /api/categories
    /api/topics
    /api/tags
    /api/files
    /api/search

These paths are examples only.

API contracts, DTOs, endpoint behavior, versioning, errors, pagination, filtering, and authorization must be designed in a dedicated API-design phase.

---

## 26. Authentication and Authorization

Administrative functionality will require authentication.

The current preferred direction is token-based authentication, potentially using JWT.

Authorization should support roles and permissions.

Conceptually:

    User
      ↓
    Authentication
      ↓
    Identity
      ↓
    Roles
      ↓
    Permissions
      ↓
    Authorized Action

Security details must be designed before implementation.

---

## 27. Security Principles

The system should follow standard security practices.

Important areas include:

- Never storing passwords in plain text.
- Secure password hashing.
- Authentication.
- Authorization.
- Role and permission validation.
- Input validation.
- File-upload validation.
- Secure error handling.
- Activity auditing.
- Protection of administrative endpoints.
- HTTPS.
- Secure configuration and secret management.

A detailed security design will be created later.

---

## 28. Frontend Direction

The current prototype uses:

- HTML
- CSS
- JavaScript

The final frontend technology has not yet been selected.

A modern frontend framework such as React may be considered later if justified by the application's requirements.

The framework should not be selected simply because it is popular.

The decision should be based on:

- Application complexity.
- State management requirements.
- API interaction.
- Maintainability.
- Developer experience.
- Mobile strategy.
- Long-term project needs.

---

## 29. Arabic and RTL Support

Arabic is the primary language for the first version.

The interface must be designed as RTL from the beginning.

Conceptually:

    <html lang="ar" dir="rtl">

RTL should influence:

- Navigation.
- Layout.
- Typography.
- Forms.
- Icons.
- Tables.
- Breadcrumbs.
- Content presentation.

RTL should not be added as an afterthought.

---

## 30. Future Language Support

The first version does not currently require English content.

However, the system architecture should avoid unnecessary decisions that would make future multilingual support difficult.

Possible future support may include:

- Arabic.
- English.
- Other languages.

The localization strategy will be analyzed before database implementation if multilingual content becomes a confirmed requirement.

---

## 31. Responsive Design

The platform should support:

- Desktop.
- Tablet.
- Mobile.

The public knowledge experience is especially important on mobile because many users may access educational content from phones.

Responsive behavior must be considered during UI/UX design rather than added after desktop implementation.

---

## 32. Mobile Strategy

A native or cross-platform mobile application is a future feature.

The architecture should allow:

    Web ──────┐
              │
    Admin ────┼── Backend API ── Database
              │
    Mobile ───┘

The future mobile application should reuse:

- Business logic.
- Authentication infrastructure.
- Database.
- Content.
- File services.

It should not require duplicating the backend.

---

## 33. Non-Functional Requirements

The platform should aim for:

### Usability

The interface should be clear and simple for non-technical users.

### Accessibility

The design should consider accessibility requirements, particularly because the platform serves educational and disability-related contexts.

Detailed accessibility standards will be defined later.

### Performance

Public content should load efficiently.

### Maintainability

The system should be structured so individual modules can be modified without unnecessary impact on unrelated areas.

### Scalability

The architecture should support reasonable future growth without premature complexity.

### Security

Administrative functionality and user data must be appropriately protected.

### Reliability

The platform should handle failures predictably and log important errors.

### Responsiveness

The interface should function correctly across common screen sizes.

### Extensibility

New sections, categories, content types, and potentially languages should be addable without rebuilding the entire system.

---

## 34. Logging and Auditing

The system may require two different concepts.

### Error Logging

Used for technical problems such as:

- Exceptions.
- Failed operations.
- Infrastructure problems.

### Activity Logging

Used for important administrative actions such as:

- Topic creation.
- Topic modification.
- Publication.
- User changes.
- Permission changes.

The exact audit requirements will be defined during security and database analysis.

---

## 35. Existing Prototype

An earlier static HTML prototype already exists in the repository.

It contains pages representing some autism-related content.

These files should currently be considered:

> Prototype / historical reference.

They are not automatically considered part of the final architecture.

They should not constrain the new system design.

Useful content or design ideas may be reused later after review.

---

## 36. Development Strategy

The project must be developed in controlled phases.

The planned process is:

    Phase 1
    Project Definition & Scope

            ↓

    Phase 2
    System Analysis

            ↓

    Phase 3
    Functional Requirements

            ↓

    Phase 4
    Non-Functional Requirements

            ↓

    Phase 5
    Roles, Use Cases & User Flows

            ↓

    Phase 6
    Content & Information Architecture

            ↓

    Phase 7
    UI/UX Design

            ↓

    Phase 8
    Technical Architecture

            ↓

    Phase 9
    Database Design

            ↓

    Phase 10
    API Design

            ↓

    Phase 11
    Authentication & Security Design

            ↓

    Phase 12
    Testing & Deployment Planning

            ↓

    Phase 13
    Implementation Planning

            ↓

    Phase 14
    Incremental Implementation

Implementation must NOT begin until the required analysis and design decisions have been reviewed.

---

## 37. Implementation Principle

When implementation eventually begins, the entire application should not be generated at once.

Implementation should proceed:

- Module by module.
- Feature by feature.
- In small reviewable steps.
- With testing at each appropriate stage.

Each major implementation step should be reviewed before moving to the next one.

---

## 38. Confirmed Decisions

The following decisions are currently considered confirmed:

- The project is called Autism Guide.
- It is a knowledge platform.
- The main domain is autism and learning difficulties.
- Arabic is the primary language.
- The user interface must support RTL.
- The current two primary knowledge sections are Autism and Learning Difficulties.
- Content should eventually be manageable rather than permanently hard-coded in HTML.
- The project will be analyzed and designed before implementation.
- Development will proceed in controlled phases.
- Future mobile support should be considered architecturally.
- The same backend should be reusable by different client applications.

---

## 39. Proposed but Not Final Decisions

The following ideas are currently preferred or proposed but are not yet final:

- ASP.NET Core Web API.
- SQL Server.
- Modular Monolith architecture.
- JWT authentication.
- Role and permission model.
- Draft → Review → Published → Archived workflow.
- React as a possible frontend technology.
- Dedicated Reviewer role.
- Tag-based related content.
- Cloud or local file storage.

These items require further analysis before being treated as final architectural decisions.

---

## 40. Undecided Items

Important decisions still requiring analysis include:

- Final content taxonomy.
- Final user roles.
- Exact permission model.
- Review and approval process.
- Final frontend technology.
- Database schema.
- API contracts.
- File-storage strategy.
- Search implementation.
- Related-content algorithm.
- Accessibility requirements.
- Backup strategy.
- Hosting environment.
- Deployment strategy.
- Monitoring strategy.
- Multilingual content strategy.
- Whether some resources require authenticated access.

---

## 41. Future Possibilities

Possible future features may include:

- Mobile application.
- English interface and content.
- Additional knowledge sections.
- Advanced search.
- Notifications.
- Saved/favorite topics.
- Personalized content.
- Content recommendations.
- Advanced analytics.
- Integration with external services.

These are future possibilities only and must not be treated as current requirements.

---

## 42. Design Principle

The project should follow one central principle:

> Build the simplest architecture that correctly solves the confirmed requirements while preserving reasonable room for future growth.

The project should avoid unnecessary:

- Technologies.
- Layers.
- Services.
- Patterns.
- Infrastructure.
- Premature optimization.

Complexity must be justified by an actual requirement.

---

## 43. Source of Truth

This document represents the current high-level system analysis.

It is not a final implementation specification.

As the project evolves:

- Confirmed decisions should be documented.
- Proposed ideas should remain clearly marked as proposals.
- Contradictions should be identified before changing existing decisions.
- Detailed subjects should receive dedicated documents.

Future project documentation may include:

    docs/
    ├── SYSTEM_ANALYSIS.md
    ├── REQUIREMENTS.md
    ├── USE_CASES.md
    ├── CONTENT_ARCHITECTURE.md
    ├── UI_UX_SPECIFICATION.md
    ├── ARCHITECTURE.md
    ├── DATABASE_DESIGN.md
    ├── API_DESIGN.md
    ├── SECURITY.md
    ├── TESTING_STRATEGY.md
    └── DEPLOYMENT.md

---

## 44. Current Project Status

**Current phase: System Analysis and Planning**

No implementation should begin yet.

The next objective is to review this system analysis, identify missing or unclear requirements, and then create the detailed functional and non-functional requirements.

---

## 45. Immediate Next Step

Before moving forward, the project should answer:

1. What exactly must Version 1 do?
2. Who will use each part of the system?
3. What content-management workflow is actually required?
4. Which requirements are essential and which are future enhancements?
5. What important requirements are currently missing from this analysis?

Only after these questions are sufficiently resolved should the project move into detailed requirements and architecture design.
