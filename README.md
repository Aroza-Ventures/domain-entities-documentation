# Event Management System - Domain Entities Documentation

## Overview

This document describes the domain entities of an event management system designed to handle the complete lifecycle of events - from creation and registration to payment processing and communication. The system supports multiple users, complex pricing structures, dynamic registration forms, and comprehensive financial tracking.

## Core Story

The system tells the story of **event organizers** who create and manage events, allowing **attendees** to register through customizable forms, handle complex **pricing and payment** scenarios, track **budgets and expenses**, and facilitate **communication** between all participants.

---

## Entity Relationships Overview

```mermaid
graph TB
    subgraph "User Management"
        AU[ApplicationUser]
        AR[ApplicationRole]
        UPA[UserPaymentAccount]
    end
    
    subgraph "Event Core"
        E[Event]
        ERF[EventRegistrationForm]
        ES[EventShare]
    end
    
    subgraph "Registration & Attendees"
        A[Attendee]
        FD[FieldDefinition]
        AFV[AttendeeFieldValue]
    end
    
    subgraph "Pricing & Payments"
        PP[PricingPlan]
        D[Discount]
        F[Fee]
        DC[DiscountCode]
        AI[AttendeeInvoice]
        AD[AppliedDiscount]
        AF[AppliedFee]
        P[Payment]
        PPS[PaymentPlanSchedule]
    end
    
    subgraph "Financial Management"
        B[Budget]
        EX[Expense]
        FU[Fund]
        T[Transaction]
    end
    
    subgraph "Communication"
        CM[ChatMessage]
        M[Message]
        CU[ContactUs]
        EMD[EmailMessageDetails]
    end
    
    subgraph "System Support"
        C[Client]
        SE[SyncEntity]
    end
    
    %% Core relationships
    AU -->|organizes| E
    AU -->|has| UPA
    AU -->|shares with| ES
    AU -->|sends| CM
    
    E -->|has| ERF
    E -->|contains| A
    E -->|has| PP
    E -->|tracks| B
    E -->|records| EX
    E -->|receives| FU
    E -->|defines| FD
    E -->|generates| AI
    
    A -->|fills| AFV
    A -->|makes| P
    A -->|has| AI
    
    FD -->|captured in| AFV
    
    PP -->|offers| D
    PP -->|charges| F
    PP -->|priced in| AI
    
    D -->|accessed via| DC
    D -->|applied as| AD
    F -->|applied as| AF
    
    AI -->|includes| AD
    AI -->|includes| AF
    AI -->|paid via| P
    AI -->|scheduled in| PPS

    style E fill:#e1f5fe
    style AU fill:#f3e5f5
    style A fill:#e8f5e8
    style AI fill:#fff3e0
```

---

## Detailed Entity Documentation

### 1. User Management Entities

#### ApplicationUser
**Purpose**: Represents system users (organizers, attendees, administrators)

**Key Responsibilities**:
- Extends ASP.NET Identity for authentication
- Organizes events
- Tracks user creation and modification metadata
- Manages payment accounts

**Relationships**:
- One-to-Many with Events (as organizer)
- One-to-Many with UserPaymentAccounts
- One-to-Many with ChatMessages (as sender/recipient)

#### ApplicationRole
**Purpose**: Defines user roles in the system

**Key Responsibilities**:
- Extends ASP.NET Identity roles
- Manages authorization levels

#### UserPaymentAccount
**Purpose**: Links users to their payment processing accounts

**Key Responsibilities**:
- Stores payment gateway subaccount information
- Enables split payments and commission tracking

### 2. Event Management Core

#### Event
**Purpose**: Central entity representing an event

**Key Responsibilities**:
- Stores event details (name, description, dates, location)
- Links to all related entities (attendees, payments, expenses)
- Tracks event status and estimated attendance
- Serves as the root aggregate for the event domain

```mermaid
graph LR
    E[Event] --> A[Attendees]
    E --> P[Payments]
    E --> B[Budgets]
    E --> EX[Expenses]
    E --> F[Funds]
    E --> PP[PricingPlans]
    E --> CM[ChatMessages]
    E --> FD[FieldDefinitions]
    E --> AI[AttendeeInvoices]
    E --> ERF[EventRegistrationForm]
```

#### EventRegistrationForm
**Purpose**: Configures registration behavior for events

**Key Responsibilities**:
- Controls registration periods
- Sets attendee limits
- Manages email notification preferences
- One-to-one relationship with Event

#### EventShare
**Purpose**: Manages collaborative access to events

**Key Responsibilities**:
- Defines granular permissions for shared users
- Enables delegation of event management tasks
- Tracks permission levels (add attendees, mark attendance, manage expenses, etc.)

### 3. Registration & Dynamic Forms

#### Attendee
**Purpose**: Represents someone registered for an event

**Key Responsibilities**:
- Links to dynamic field values
- Associates with payments and invoices
- Maintains event-specific registration data

#### FieldDefinition
**Purpose**: Defines custom registration form fields

**Key Responsibilities**:
- Supports multiple data types (Text, Number, Date, Boolean, Dropdown)
- Configures field requirements and validation
- Controls field visibility and ordering
- Stores dropdown options as JSON

```mermaid
graph TD
    FD[FieldDefinition] --> |defines structure| AFV[AttendeeFieldValue]
    A[Attendee] --> |provides data| AFV
    AFV --> |stores| TV[TextValue]
    AFV --> |stores| NV[NumberValue]
    AFV --> |stores| DV[DateValue]
    AFV --> |stores| BV[BooleanValue]
```

#### AttendeeFieldValue
**Purpose**: Stores actual values for dynamic form fields

**Key Responsibilities**:
- Links attendees to their form responses
- Supports multiple data types through separate value columns
- Maintains referential integrity to field definitions

### 4. Pricing & Payment System

#### PricingPlan
**Purpose**: Defines pricing tiers for events

**Key Responsibilities**:
- Sets base prices for event access
- Groups related discounts and fees
- Supports multiple pricing strategies per event

#### Discount & DiscountCode
**Purpose**: Manages promotional pricing

**Key Responsibilities**:
- Supports percentage and fixed-amount discounts
- Controls usage limits and date ranges
- Links to specific discount codes for access
- Tracks application history

#### Fee
**Purpose**: Manages additional charges

**Key Responsibilities**:
- Adds processing fees, service charges, etc.
- Supports mandatory and optional fees
- Calculates based on percentage or fixed amounts

#### AttendeeInvoice
**Purpose**: Comprehensive billing document for each attendee

**Key Responsibilities**:
- Combines base pricing with applied discounts and fees
- Calculates total amounts due
- Tracks payment status
- Supports complex pricing scenarios

```mermaid
graph TB
    PP[PricingPlan BasePrice] --> AI[AttendeeInvoice]
    D[Discounts] --> AD[AppliedDiscount] --> AI
    F[Fees] --> AF[AppliedFee] --> AI
    AI --> |TotalAmountDue = BasePrice - Discounts + Fees| Total[Final Amount]
    AI --> PS[PaymentStatus]
```

### 5. Financial Management

#### Budget
**Purpose**: Planned expenses for events

**Key Responsibilities**:
- Tracks expected costs by category
- Supports quantity-based budgeting
- Links to specific events and dates

#### Expense
**Purpose**: Actual expenditures for events

**Key Responsibilities**:
- Records real costs with categories
- Tracks purchase dates and quantities
- Enables budget vs. actual analysis

#### Fund
**Purpose**: Money received for events

**Key Responsibilities**:
- Tracks incoming funds and donations
- Records receipt dates and sources
- Balances against expenses

### 6. Payment Processing

#### Payment
**Purpose**: Individual payment transactions

**Key Responsibilities**:
- Links attendees to their payments
- Stores payment method and transaction details
- Tracks payment timing

#### PaymentPlanSchedule
**Purpose**: Manages installment payments

**Key Responsibilities**:
- Breaks large payments into installments
- Tracks payment plan progress
- Manages payment plan lifecycle

#### Transaction
**Purpose**: Gateway transaction records

**Key Responsibilities**:
- Stores payment gateway responses
- Tracks transaction status and references
- Links to external payment systems

### 7. Communication System

#### ChatMessage
**Purpose**: Event-specific messaging

**Key Responsibilities**:
- Enables organizer-attendee communication
- Supports multiple message types (text, image, video, audio, document)
- Tracks message delivery status
- Provides broadcast and direct messaging

```mermaid
graph LR
    AU1[ApplicationUser - Sender] --> CM[ChatMessage]
    AU2[ApplicationUser - Recipient] --> CM
    CM --> MT{MessageType}
    MT --> Text
    MT --> Image
    MT --> Video
    MT --> Audio
    MT --> Document
    CM --> MS{MessageStatus}
    MS --> Pending
    MS --> Sent
    MS --> Delivered
    MS --> Failed
    MS --> Read
```

#### Message
**Purpose**: Email logging system

**Key Responsibilities**:
- Tracks sent emails
- Stores recipients and content
- Maintains audit trail

### 8. System Support

#### Client
**Purpose**: Device and user tracking

**Key Responsibilities**:
- Manages device identifiers
- Supports offline synchronization
- Tracks payment processing details

#### SyncEntity
**Purpose**: Data synchronization support

**Key Responsibilities**:
- Tracks data changes for offline clients
- Manages synchronization operations
- Supports conflict resolution

---

## Key Design Patterns

### 1. Aggregate Design
- **Event** serves as the main aggregate root
- Most entities are accessed through Event relationships
- Maintains consistency boundaries

### 2. Dynamic Field System
- **FieldDefinition** + **AttendeeFieldValue** enables flexible forms
- Supports multiple data types without schema changes
- Maintains type safety through separate value columns

### 3. Applied Pattern for Pricing
- **AppliedDiscount** and **AppliedFee** capture pricing decisions at invoice time
- Preserves historical pricing even if base rules change
- Enables complex pricing calculations

### 4. Audit Trail
- **EntityBase** provides consistent auditing across all entities
- Tracks creation, modification, and deletion
- Supports compliance and debugging

### 5. Communication Abstraction
- **ChatMessage** supports multiple message types
- Flexible sender/recipient model supports broadcasts
- Status tracking enables delivery confirmation

---

## Business Rules

### Registration Rules
1. Attendees can only register if the registration form allows it
2. Field values must match their field definitions
3. Required fields must be completed

### Pricing Rules
1. Invoice totals are calculated: Base Price - Discounts + Fees
2. Discounts and fees are captured when invoices are created
3. Payment plans can spread invoice totals across installments

### Access Control Rules
1. Event organizers have full access to their events
2. Shared users have limited access based on EventShare permissions
3. Attendees can only see their own registration and payment data

### Financial Rules
1. All monetary amounts are tracked in decimal for precision
2. Budget vs. actual reporting compares Budget and Expense entities
3. Fund entities track incoming money separate from payments

---

## Data Flow Examples

### 1. Event Registration Flow
```mermaid
sequenceDiagram
    participant U as User
    participant E as Event
    participant FD as FieldDefinition
    participant A as Attendee
    participant AFV as AttendeeFieldValue
    participant PP as PricingPlan
    participant AI as AttendeeInvoice
    
    U->>E: Access registration form
    E->>FD: Load field definitions
    U->>A: Create attendee record
    U->>AFV: Submit field values
    A->>PP: Select pricing plan
    PP->>AI: Generate invoice with pricing
```

### 2. Payment Processing Flow
```mermaid
sequenceDiagram
    participant A as Attendee
    participant AI as AttendeeInvoice
    participant P as Payment
    participant T as Transaction
    participant PPS as PaymentPlanSchedule
    
    A->>AI: Review invoice
    AI->>P: Process payment
    P->>T: Record transaction
    alt Full Payment
        P->>AI: Mark as Paid
    else Partial Payment
        P->>PPS: Create payment plan
        PPS->>AI: Update status to PaymentPlanInProgress
    end
```
