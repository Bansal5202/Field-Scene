# Software Requirements Specification (SRS)
**Field Scene - Field Workforce Management Module**  
**Integration with MINOP HRMS System**

---

**Document Version:** 1.0  
**Date:** January 08, 2025  
**Project:** Field Scene SaaS Integration  
**System:** MINOP Time & Attendance + Field Scene Module  

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [System Overview](#2-system-overview)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [System Architecture](#5-system-architecture)
6. [Integration Requirements](#6-integration-requirements)
7. [User Roles & Permissions](#7-user-roles--permissions)
8. [API Specifications](#8-api-specifications)
9. [Database Design](#9-database-design)
10. [Security Requirements](#10-security-requirements)
11. [Testing Requirements](#11-testing-requirements)
12. [Deployment & Maintenance](#12-deployment--maintenance)

---

## 1. Introduction

### 1.1 Purpose
Field Scene is a comprehensive field workforce management module that integrates seamlessly with the existing MINOP Time & Attendance and HRMS system. It provides real-time GPS tracking, location-based attendance, task management, and intelligent analytics for field-based operations.

### 1.2 Scope
The Field Scene module will be implemented as:
- **Backend**: New .NET 9 microservice architecture
- **Frontend**: Integrated module within existing MINOP ASP.NET MVC application
- **Integration**: Seamless data synchronization with existing MINOP HRMS system

### 1.3 Target Audience
- **Primary Users**: Field employees, supervisors, HR managers, system administrators
- **Industries**: Logistics, sales teams, service technicians, healthcare workers, FMCG distribution
- **Scale**: SMEs with 20-100+ field employees

### 1.4 System Context
Field Scene operates within the existing MINOP ecosystem:
- Extends current attendance management capabilities
- Integrates with existing employee master data
- Maintains consistency with current HRMS workflows
- Provides specialized field workforce management features

---

## 2. System Overview

### 2.1 Business Context
Field Scene addresses the critical need for real-time visibility and management of field workforce operations in India. The system provides:

- **Real-time Workforce Visibility**: Live location tracking of field employees
- **Automated Attendance Management**: GPS and selfie-based attendance validation  
- **Task Management**: Assignment, tracking, and completion of field tasks
- **Intelligent Analytics**: Performance insights and route optimization
- **Compliance Management**: Indian labor law compliance and audit trails

### 2.2 Key Differentiators
- **Seamless MINOP Integration**: Native integration with existing HRMS system
- **Indian Market Focus**: Localized features, WhatsApp notifications, Razorpay integration
- **Mobile-First Design**: Progressive web app optimized for field operations
- **Offline Capabilities**: Critical functions work without internet connectivity
- **Multi-Tenant Architecture**: Scalable SaaS platform for multiple organizations

### 2.3 Success Metrics
- **Performance**: 99.9% uptime, <200ms API response time, 5000+ concurrent users
- **Adoption**: 90% field employee daily usage, 95% attendance accuracy
- **Business Impact**: 25% reduction in manual supervision, 30% improvement in task completion rates

---

## 3. Functional Requirements

### 3.1 GPS-Based Attendance Management

#### 3.1.1 Location-Based Check-In/Out
- **REQ-001**: Employees must mark attendance using GPS coordinates with accuracy validation
- **REQ-002**: System shall validate employee location against configured geo-fences
- **REQ-003**: Attendance marking requires GPS accuracy of ≤20 meters
- **REQ-004**: System shall auto-mark attendance when employee enters designated work zones
- **REQ-005**: Offline attendance capability with automatic sync when connectivity restored

#### 3.1.2 Selfie Verification
- **REQ-006**: Mandatory selfie capture during attendance marking for identity verification
- **REQ-007**: Photo quality validation with minimum resolution requirements
- **REQ-008**: Face detection and matching with stored employee photos
- **REQ-009**: Anti-spoofing measures to prevent photo-based fraud
- **REQ-010**: Secure storage and encryption of biometric data

#### 3.1.3 Geo-Fencing Management
- **REQ-011**: Administrative interface for creating and managing geo-fences
- **REQ-012**: Support for multiple geo-fence types (circular, polygonal, route-based)
- **REQ-013**: Configurable tolerance levels for geo-fence boundaries
- **REQ-014**: Real-time validation of employee locations against geo-fences
- **REQ-015**: Automatic alerts for geo-fence violations

### 3.2 Real-Time Workforce Tracking

#### 3.2.1 Live Location Monitoring
- **REQ-016**: Real-time location tracking of all active field employees
- **REQ-017**: Live map dashboard showing employee positions and status
- **REQ-018**: Breadcrumb trail recording for historical movement analysis
- **REQ-019**: Configurable tracking intervals (1-15 minutes) based on role/activity
- **REQ-020**: Battery optimization for extended field operations

#### 3.2.2 Route and Movement Analytics
- **REQ-021**: Daily, weekly, monthly route analysis and reporting
- **REQ-022**: Distance calculation and travel time analysis
- **REQ-023**: Route optimization suggestions based on task locations
- **REQ-024**: Speed monitoring and unsafe driving alerts
- **REQ-025**: Integration with traffic data for accurate ETA calculations

### 3.3 Task Management System

#### 3.3.1 Task Assignment and Distribution
- **REQ-026**: Dynamic task assignment by supervisor with real-time notifications
- **REQ-027**: Task prioritization (High, Medium, Low) with deadline management
- **REQ-028**: Location-based task assignment with proximity optimization
- **REQ-029**: Bulk task assignment capabilities for recurring activities
- **REQ-030**: Task templates for common field activities

#### 3.3.2 Task Execution and Tracking
- **REQ-031**: Mobile interface for task viewing, updates, and completion
- **REQ-032**: Photo/document upload for task completion verification
- **REQ-033**: Digital signature capture for service completion
- **REQ-034**: Time tracking for task duration analysis
- **REQ-035**: Location validation for task start and completion

#### 3.3.3 Task Workflow Management
- **REQ-036**: Configurable approval workflows for task completion
- **REQ-037**: Task escalation based on overdue conditions
- **REQ-038**: Supervisor review and approval interface
- **REQ-039**: Task rescheduling and reassignment capabilities
- **REQ-040**: Integration with customer feedback collection

### 3.4 Leave and Break Management

#### 3.4.1 Field-Based Leave Applications
- **REQ-041**: Mobile leave application with location verification
- **REQ-042**: Emergency leave requests with immediate supervisor notification
- **REQ-043**: Integration with existing MINOP leave management system
- **REQ-044**: Leave balance checking and validation
- **REQ-045**: Multi-level approval workflow for leave requests

#### 3.4.2 Break and Rest Period Tracking
- **REQ-046**: Break time recording with location validation
- **REQ-047**: Configurable break duration limits and compliance monitoring
- **REQ-048**: Rest period analysis for labor law compliance
- **REQ-049**: Automatic break reminders based on work duration
- **REQ-050**: Integration with attendance calculations

### 3.5 Communication and Notifications

#### 3.5.1 WhatsApp Business Integration
- **REQ-051**: Automated WhatsApp notifications for attendance reminders
- **REQ-052**: Task assignment and update notifications via WhatsApp
- **REQ-053**: Daily work summary reports sent via WhatsApp
- **REQ-054**: Emergency alerts and SOS notifications
- **REQ-055**: Multi-language support for localized communication

#### 3.5.2 In-App Communication
- **REQ-056**: Real-time messaging between supervisors and field employees
- **REQ-057**: Broadcast messaging for company announcements
- **REQ-058**: File and image sharing capabilities
- **REQ-059**: Group chat functionality for team coordination
- **REQ-060**: Message read receipts and delivery status

### 3.6 Reporting and Analytics

#### 3.6.1 Attendance and Productivity Reports
- **REQ-061**: Comprehensive attendance reports with GPS validation
- **REQ-062**: Productivity analysis based on task completion rates
- **REQ-063**: Route efficiency and optimization reports
- **REQ-064**: Employee performance benchmarking
- **REQ-065**: Compliance reports for labor law adherence

#### 3.6.2 Custom Reporting and Dashboards
- **REQ-066**: Configurable dashboard with role-based metrics
- **REQ-067**: Custom report builder with drag-and-drop interface
- **REQ-068**: Scheduled report generation and email delivery
- **REQ-069**: Export capabilities (PDF, Excel, CSV)
- **REQ-070**: Real-time alerts based on configurable thresholds

---

## 4. Non-Functional Requirements

### 4.1 Performance Requirements

#### 4.1.1 Response Time and Throughput
- **NFR-001**: API response time ≤200ms for 95% of requests
- **NFR-002**: Support 5000+ concurrent mobile device connections
- **NFR-003**: GPS data processing within 5 seconds of receipt
- **NFR-004**: Real-time map updates with ≤3 second latency
- **NFR-005**: Offline data sync completion within 30 seconds of connectivity restoration

#### 4.1.2 Scalability Requirements
- **NFR-006**: Horizontal scaling capability for microservices architecture
- **NFR-007**: Auto-scaling based on load with 95% efficiency
- **NFR-008**: Database optimization for 100,000+ daily location records per user
- **NFR-009**: CDN integration for global asset delivery
- **NFR-010**: Load balancing across multiple server instances

### 4.2 Availability and Reliability

#### 4.2.1 Uptime Requirements
- **NFR-011**: 99.9% system availability (8.76 hours downtime/year)
- **NFR-012**: Planned maintenance windows ≤4 hours monthly
- **NFR-013**: Disaster recovery with RTO ≤4 hours, RPO ≤1 hour
- **NFR-014**: Automated failover for critical system components
- **NFR-015**: Health monitoring with proactive alerting

#### 4.2.2 Data Integrity and Backup
- **NFR-016**: Automated daily backups with 30-day retention
- **NFR-017**: Real-time data replication for critical information
- **NFR-018**: Point-in-time recovery capability
- **NFR-019**: Data corruption detection and prevention
- **NFR-020**: Regular backup restoration testing

### 4.3 Security Requirements

#### 4.3.1 Data Protection
- **NFR-021**: End-to-end encryption for all location and biometric data
- **NFR-022**: AES-256 encryption for data at rest
- **NFR-023**: TLS 1.3 for data in transit
- **NFR-024**: Indian data residency compliance
- **NFR-025**: GDPR compliance for international operations

#### 4.3.2 Authentication and Authorization
- **NFR-026**: Multi-factor authentication for administrative users
- **NFR-027**: JWT-based API authentication with token refresh
- **NFR-028**: Role-based access control with granular permissions
- **NFR-029**: Session management with automatic timeout
- **NFR-030**: API rate limiting and DDoS protection

### 4.4 Usability and Accessibility

#### 4.4.1 Mobile User Experience
- **NFR-031**: Progressive Web App (PWA) with offline capabilities
- **NFR-032**: Responsive design for iOS and Android devices
- **NFR-033**: Touch-optimized interface for field operations
- **NFR-034**: Voice input capabilities for hands-free operation
- **NFR-035**: Battery optimization for extended field use

#### 4.4.2 Accessibility Compliance
- **NFR-036**: WCAG 2.1 AA compliance for web interfaces
- **NFR-037**: Screen reader compatibility
- **NFR-038**: High contrast mode support
- **NFR-039**: Keyboard navigation support
- **NFR-040**: Multi-language support (English, Hindi, regional languages)

---

## 5. System Architecture

### 5.1 Microservice Architecture Overview

#### 5.1.1 Core Services Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway                              │
│              (Authentication, Routing, Rate Limiting)       │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
┌───────▼────────┐   ┌────────▼────────┐   ┌───────▼────────┐
│   Field Scene  │   │   Location      │   │   Task         │
│   Auth Service │   │   Service       │   │   Service      │
│   (.NET 9)     │   │   (.NET 9)      │   │   (.NET 9)     │
└────────────────┘   └─────────────────┘   └────────────────┘
        │                     │                     │
┌───────▼────────┐   ┌────────▼────────┐   ┌───────▼────────┐
│   Notification │   │   Analytics     │   │   Integration  │
│   Service      │   │   Service       │   │   Service      │
│   (.NET 9)     │   │   (.NET 9)      │   │   (.NET 9)     │
└────────────────┘   └─────────────────┘   └────────────────┘
```

#### 5.1.2 Data Layer Architecture
```
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│   PostgreSQL    │   │     Redis       │   │   File Storage  │
│   (Primary DB)  │   │   (Caching)     │   │   (Images/Docs) │
└─────────────────┘   └─────────────────┘   └─────────────────┘
        │                     │                     │
┌───────▼─────────────────────▼─────────────────────▼───────┐
│            Message Queue (RabbitMQ/Azure Service Bus)     │
└───────────────────────────────────────────────────────────┘
```

### 5.2 Frontend Integration Architecture

#### 5.2.1 MINOP System Integration
```
┌─────────────────────────────────────────────────────────────┐
│                 Existing MINOP Frontend                    │
│              (ASP.NET MVC + DevExpress)                    │
├─────────────────────────────────────────────────────────────┤
│  Dashboard  │  Attendance  │  Reports  │  Field Scene    │  │
│             │              │           │  (New Module)   │  │
└─────────────────────────────────────────────────────────────┘
```

#### 5.2.2 Mobile Progressive Web App
```
┌─────────────────────────────────────────────────────────────┐
│                Field Scene Mobile PWA                      │
├─────────────────────────────────────────────────────────────┤
│  Attendance  │  Tasks  │  Location  │  Messages  │  Profile │
│   Check-in   │  List   │  Tracking  │   Chat     │ Settings │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 Integration Points

#### 5.3.1 MINOP HRMS Integration
- **Employee Master Data**: Bidirectional sync with existing employee records
- **Attendance Integration**: Field attendance data flows into MINOP attendance system
- **Payroll Integration**: Field allowances and overtime calculations
- **Leave Management**: Integration with existing leave policies and balances
- **Reporting Integration**: Field reports accessible through existing report modules

#### 5.3.2 External API Integrations
- **Google Maps API**: Location services, geo-coding, route optimization
- **WhatsApp Business API**: Notifications and communication
- **Razorpay Payouts API**: Automated field allowance disbursement
- **Weather API**: Weather conditions for field safety
- **SMS Gateway**: Backup communication channel

---

## 6. Integration Requirements

### 6.1 MINOP HRMS System Integration

#### 6.1.1 Data Synchronization
- **INT-001**: Real-time synchronization of employee master data
- **INT-002**: Bidirectional sync of attendance records
- **INT-003**: Integration with existing shift and schedule management
- **INT-004**: Leave balance and policy synchronization
- **INT-005**: Department and hierarchy data integration

#### 6.1.2 Authentication Integration  
- **INT-006**: Single Sign-On (SSO) with existing MINOP authentication
- **INT-007**: Role and permission inheritance from MINOP system
- **INT-008**: Multi-tenant architecture supporting existing MINOP tenants
- **INT-009**: Session management consistency across modules
- **INT-010**: Password policy enforcement from MINOP settings

#### 6.1.3 Reporting Integration
- **INT-011**: Field Scene reports accessible through MINOP report menu
- **INT-012**: Consistent report styling and export formats
- **INT-013**: Scheduled report integration with existing email system
- **INT-014**: Dashboard widgets integration with MINOP dashboard
- **INT-015**: Analytics data feeding into existing MINOP analytics

### 6.2 External Service Integrations

#### 6.2.1 WhatsApp Business API Integration
- **INT-016**: Automated attendance reminder notifications
- **INT-017**: Task assignment and status update notifications
- **INT-018**: Daily/weekly summary report delivery
- **INT-019**: Emergency alert and SOS message delivery
- **INT-020**: Multi-language template support for localized communication

#### 6.2.2 Razorpay Payouts Integration
- **INT-021**: Automated field allowance calculation and disbursement
- **INT-022**: Performance-based bonus payment processing
- **INT-023**: Expense reimbursement automation
- **INT-024**: Payment status tracking and reconciliation
- **INT-025**: Integration with existing payroll processing

#### 6.2.3 Google Maps/MapMyIndia Integration
- **INT-026**: Real-time location tracking and geo-coding
- **INT-027**: Route optimization and navigation assistance
- **INT-028**: Traffic data integration for accurate ETAs
- **INT-029**: Reverse geo-coding for address resolution
- **INT-030**: Offline map capabilities for remote areas

---

## 7. User Roles & Permissions

### 7.1 Role Hierarchy

#### 7.1.1 System Administrator
**Permissions:**
- System configuration and settings management
- User role and permission management
- Integration settings and API key management
- System monitoring and health checks
- Database backup and maintenance operations

**Access Level:** Full system access
**Modules:** All modules with administrative privileges

#### 7.1.2 HR Manager
**Permissions:**
- Employee master data management
- Attendance policy configuration
- Leave policy management
- Comprehensive reporting and analytics
- Payroll integration settings

**Access Level:** Organization-wide data access
**Modules:** Employee management, Attendance, Reports, Analytics

#### 7.1.3 Field Supervisor/Manager
**Permissions:**
- Team member location tracking
- Task assignment and monitoring
- Attendance approval and correction
- Team performance analytics
- Real-time notification management

**Access Level:** Assigned team/region data access
**Modules:** Team Dashboard, Task Management, Attendance Monitoring, Reports

#### 7.1.4 Field Employee
**Permissions:**
- Personal attendance marking
- Task viewing and status updates
- Leave application submission
- Personal profile management
- Mobile app access

**Access Level:** Personal data and assigned tasks only
**Modules:** Mobile Attendance, Task List, Profile, Messages

### 7.2 Multi-Tenant Permissions

#### 7.2.1 Tenant Isolation
- **Complete data separation** between different organizations
- **Configurable features** based on tenant subscription plan
- **Independent geo-fence configurations** per tenant
- **Customizable branding and UI themes** per tenant
- **Separate API rate limits** and usage quotas

#### 7.2.2 Cross-Tenant Administration
- **Super Admin role** for platform management
- **Tenant-specific admin roles** with organization-level access
- **Feature toggles** based on subscription plans
- **Usage analytics** and billing integration
- **Support ticketing** system with tenant context

---

## 8. API Specifications

### 8.1 Authentication APIs

#### 8.1.1 Authentication Endpoints
```
POST /api/auth/login
POST /api/auth/refresh-token
POST /api/auth/logout
GET  /api/auth/user-profile
PUT  /api/auth/change-password
```

#### 8.1.2 Authentication Flow
```json
POST /api/auth/login
{
  "email": "employee@company.com",
  "password": "securePassword",
  "deviceId": "unique-device-identifier",
  "pushToken": "firebase-token"
}

Response:
{
  "accessToken": "jwt-access-token",
  "refreshToken": "jwt-refresh-token",
  "user": {
    "id": "employee-id",
    "name": "Employee Name",
    "role": "field-employee",
    "permissions": ["attendance.mark", "tasks.view"]
  }
}
```

### 8.2 Location and Attendance APIs

#### 8.2.1 Attendance Endpoints
```
POST /api/attendance/check-in
POST /api/attendance/check-out
GET  /api/attendance/status
GET  /api/attendance/history
POST /api/attendance/correction-request
```

#### 8.2.2 Location Tracking Endpoints
```
POST /api/location/update
GET  /api/location/current/{employeeId}
GET  /api/location/history/{employeeId}
GET  /api/location/team-locations
POST /api/geofence/validate
```

#### 8.2.3 Attendance Check-in API
```json
POST /api/attendance/check-in
{
  "employeeId": "emp-12345",
  "latitude": 19.076090,
  "longitude": 72.877426,
  "accuracy": 10.5,
  "address": "Bandra Kurla Complex, Mumbai",
  "selfieImage": "base64-encoded-image",
  "deviceInfo": {
    "platform": "android",
    "version": "11.0",
    "model": "Samsung Galaxy"
  }
}

Response:
{
  "success": true,
  "attendanceId": "att-67890",
  "checkInTime": "2025-01-08T09:15:30Z",
  "location": {
    "latitude": 19.076090,
    "longitude": 72.877426,
    "address": "Bandra Kurla Complex, Mumbai"
  },
  "geofenceStatus": "inside",
  "message": "Check-in successful"
}
```

### 8.3 Task Management APIs

#### 8.3.1 Task Endpoints
```
GET  /api/tasks/assigned/{employeeId}
POST /api/tasks/create
PUT  /api/tasks/{taskId}/status
POST /api/tasks/{taskId}/complete
GET  /api/tasks/{taskId}/details
```

#### 8.3.2 Task Assignment API
```json
POST /api/tasks/create
{
  "title": "Customer Visit - ABC Corp",
  "description": "Quarterly business review meeting",
  "assignedTo": "emp-12345",
  "priority": "high",
  "dueDate": "2025-01-08T17:00:00Z",
  "location": {
    "latitude": 19.076090,
    "longitude": 72.877426,
    "address": "ABC Corp Office, Mumbai",
    "radius": 100
  },
  "attachments": ["file-url-1", "file-url-2"],
  "customFields": {
    "customerContact": "+91-9876543210",
    "expectedDuration": "2 hours"
  }
}
```

### 8.4 Reporting and Analytics APIs

#### 8.4.1 Report Endpoints
```
GET  /api/reports/attendance-summary
GET  /api/reports/productivity-analysis
GET  /api/reports/route-optimization
POST /api/reports/custom-report
GET  /api/reports/export/{reportId}
```

#### 8.4.2 Analytics Dashboard API
```json
GET /api/analytics/dashboard-metrics
{
  "dateRange": {
    "startDate": "2025-01-01",
    "endDate": "2025-01-08"
  },
  "filters": {
    "department": "sales",
    "region": "mumbai"
  }
}

Response:
{
  "metrics": {
    "totalEmployees": 150,
    "activeToday": 142,
    "attendanceRate": 94.7,
    "tasksCompleted": 89,
    "averageResponseTime": "2.3 hours"
  },
  "charts": {
    "attendanceTrend": [/* time series data */],
    "taskCompletion": [/* completion rate data */],
    "locationHeatmap": [/* location distribution data */]
  }
}
```

---

## 9. Database Design

### 9.1 Core Entity Relationships

#### 9.1.1 Employee and Organization Entities
```sql
-- Organizations (Multi-tenant support)
CREATE TABLE Organizations (
    Id UUID PRIMARY KEY,
    Name NVARCHAR(200) NOT NULL,
    Code NVARCHAR(50) UNIQUE NOT NULL,
    SubscriptionPlan NVARCHAR(50),
    IsActive BIT DEFAULT 1,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    UpdatedAt DATETIME2 DEFAULT GETUTCDATE()
);

-- Field Employees (Extension of MINOP employees)
CREATE TABLE FieldEmployees (
    Id UUID PRIMARY KEY,
    OrganizationId UUID FOREIGN KEY REFERENCES Organizations(Id),
    MinopEmployeeId NVARCHAR(50), -- Integration with MINOP system
    EmployeeCode NVARCHAR(50) NOT NULL,
    Name NVARCHAR(200) NOT NULL,
    Email NVARCHAR(200),
    Phone NVARCHAR(20),
    Role NVARCHAR(50), -- field-employee, supervisor, manager
    DepartmentId UUID,
    SupervisorId UUID FOREIGN KEY REFERENCES FieldEmployees(Id),
    IsActive BIT DEFAULT 1,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    UpdatedAt DATETIME2 DEFAULT GETUTCDATE()
);
```

#### 9.1.2 Location and Geofence Entities
```sql
-- Geofences
CREATE TABLE Geofences (
    Id UUID PRIMARY KEY,
    OrganizationId UUID FOREIGN KEY REFERENCES Organizations(Id),
    Name NVARCHAR(200) NOT NULL,
    Type NVARCHAR(50), -- circular, polygon, route
    Coordinates TEXT, -- JSON array of lat/lng points
    Radius DECIMAL(10,2), -- For circular geofences
    Address NVARCHAR(500),
    IsActive BIT DEFAULT 1,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE()
);

-- Location History
CREATE TABLE LocationHistory (
    Id UUID PRIMARY KEY,
    EmployeeId UUID FOREIGN KEY REFERENCES FieldEmployees(Id),
    Latitude DECIMAL(10,8) NOT NULL,
    Longitude DECIMAL(11,8) NOT NULL,
    Accuracy DECIMAL(10,2),
    Address NVARCHAR(500),
    Activity NVARCHAR(50), -- moving, stationary, in_vehicle
    Speed DECIMAL(10,2),
    Timestamp DATETIME2 NOT NULL,
    DeviceInfo TEXT, -- JSON with device details
    INDEX IX_LocationHistory_Employee_Timestamp (EmployeeId, Timestamp)
);
```

#### 9.1.3 Attendance and Task Entities
```sql
-- Field Attendance
CREATE TABLE FieldAttendance (
    Id UUID PRIMARY KEY,
    EmployeeId UUID FOREIGN KEY REFERENCES FieldEmployees(Id),
    CheckInTime DATETIME2,
    CheckOutTime DATETIME2,
    CheckInLatitude DECIMAL(10,8),
    CheckInLongitude DECIMAL(11,8),
    CheckOutLatitude DECIMAL(10,8),
    CheckOutLongitude DECIMAL(11,8),
    CheckInAddress NVARCHAR(500),
    CheckOutAddress NVARCHAR(500),
    CheckInSelfie NVARCHAR(500), -- File path
    CheckOutSelfie NVARCHAR(500),
    WorkingHours DECIMAL(10,2),
    Status NVARCHAR(50), -- present, absent, partial
    IsGeofenceValidated BIT,
    MinopAttendanceId NVARCHAR(50), -- Integration reference
    CreatedAt DATETIME2 DEFAULT GETUTCDATE()
);

-- Tasks
CREATE TABLE Tasks (
    Id UUID PRIMARY KEY,
    OrganizationId UUID FOREIGN KEY REFERENCES Organizations(Id),
    Title NVARCHAR(200) NOT NULL,
    Description TEXT,
    AssignedTo UUID FOREIGN KEY REFERENCES FieldEmployees(Id),
    AssignedBy UUID FOREIGN KEY REFERENCES FieldEmployees(Id),
    Priority NVARCHAR(20), -- high, medium, low
    Status NVARCHAR(50), -- assigned, in_progress, completed, cancelled
    DueDate DATETIME2,
    StartTime DATETIME2,
    CompletionTime DATETIME2,
    LocationLatitude DECIMAL(10,8),
    LocationLongitude DECIMAL(11,8),
    LocationAddress NVARCHAR(500),
    LocationRadius DECIMAL(10,2),
    CompletionNotes TEXT,
    Attachments TEXT, -- JSON array of file URLs
    CustomFields TEXT, -- JSON for flexible data
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    UpdatedAt DATETIME2 DEFAULT GETUTCDATE()
);
```

### 9.2 Integration Tables

#### 9.2.1 MINOP System Integration
```sql
-- MINOP Integration Mapping
CREATE TABLE MinopIntegration (
    Id UUID PRIMARY KEY,
    OrganizationId UUID FOREIGN KEY REFERENCES Organizations(Id),
    MinopTenantId NVARCHAR(100),
    MinopApiUrl NVARCHAR(500),
    ApiKey NVARCHAR(500), -- Encrypted
    LastSyncTime DATETIME2,
    SyncStatus NVARCHAR(50),
    IsActive BIT DEFAULT 1
);

-- Sync Log for tracking data synchronization
CREATE TABLE SyncLog (
    Id UUID PRIMARY KEY,
    IntegrationId UUID FOREIGN KEY REFERENCES MinopIntegration(Id),
    EntityType NVARCHAR(100), -- employee, attendance, leave
    EntityId NVARCHAR(100),
    SyncDirection NVARCHAR(20), -- inbound, outbound
    Status NVARCHAR(50), -- success, failed, pending
    ErrorMessage TEXT,
    SyncTime DATETIME2 DEFAULT GETUTCDATE()
);
```

### 9.3 Performance Optimization

#### 9.3.1 Indexing Strategy
```sql
-- Critical indexes for performance
CREATE INDEX IX_LocationHistory_Employee_Date 
ON LocationHistory (EmployeeId, CAST(Timestamp AS DATE));

CREATE INDEX IX_FieldAttendance_Employee_Date 
ON FieldAttendance (EmployeeId, CAST(CheckInTime AS DATE));

CREATE INDEX IX_Tasks_AssignedTo_Status 
ON Tasks (AssignedTo, Status) WHERE Status != 'completed';

CREATE INDEX IX_Organizations_Code 
ON Organizations (Code) WHERE IsActive = 1;
```

#### 9.3.2 Partitioning Strategy
```sql
-- Partition LocationHistory by month for performance
CREATE PARTITION FUNCTION LocationHistoryPartition (DATETIME2)
AS RANGE RIGHT FOR VALUES (
    '2025-01-01', '2025-02-01', '2025-03-01', 
    '2025-04-01', '2025-05-01', '2025-06-01'
);

CREATE PARTITION SCHEME LocationHistoryScheme
AS PARTITION LocationHistoryPartition
TO (LocationHistory_Jan, LocationHistory_Feb, 
    LocationHistory_Mar, LocationHistory_Apr, 
    LocationHistory_May, LocationHistory_Jun);
```

---

## 10. Security Requirements

### 10.1 Data Security

#### 10.1.1 Encryption Requirements
- **SEC-001**: All location data encrypted with AES-256 encryption at rest
- **SEC-002**: Biometric data (selfies) encrypted and stored separately
- **SEC-003**: TLS 1.3 mandatory for all API communications
- **SEC-004**: Database connection strings encrypted in configuration
- **SEC-005**: API keys and sensitive configuration encrypted with Azure Key Vault

#### 10.1.2 Data Privacy and Compliance
- **SEC-006**: Indian data residency compliance - all data stored in Indian data centers
- **SEC-007**: GDPR compliance for international operations
- **SEC-008**: Right to erasure - complete data deletion capability
- **SEC-009**: Data retention policies with automatic purging
- **SEC-010**: Privacy impact assessment documentation

### 10.2 Authentication and Authorization

#### 10.2.1 Access Control
- **SEC-011**: Multi-factor authentication for administrative users
- **SEC-012**: JWT tokens with 15-minute expiry and refresh token rotation
- **SEC-013**: Role-based access control with principle of least privilege
- **SEC-014**: Session management with automatic timeout after inactivity
- **SEC-015**: Device-based authentication for mobile apps

#### 10.2.2 API Security
- **SEC-016**: API rate limiting - 1000 requests per hour per user
- **SEC-017**: Request/response logging for audit trails
- **SEC-018**: Input validation and SQL injection prevention
- **SEC-019**: XSS protection for all user inputs
- **SEC-020**: CORS policy configuration for allowed domains

### 10.3 Operational Security

#### 10.3.1 Location Data Protection
- **SEC-021**: Location spoofing detection and prevention
- **SEC-022**: Geofence validation using multiple data points
- **SEC-023**: Anomaly detection for unusual location patterns
- **SEC-024**: Mock location detection on mobile devices
- **SEC-025**: Location data anonymization for analytics

#### 10.3.2 System Security
- **SEC-026**: Regular security scanning and vulnerability assessment
- **SEC-027**: Penetration testing quarterly
- **SEC-028**: Infrastructure hardening following CIS benchmarks
- **SEC-029**: DDoS protection and mitigation
- **SEC-030**: Incident response plan with 4-hour response SLA

---

## 11. Testing Requirements

### 11.1 Functional Testing

#### 11.1.1 Unit Testing
- **TEST-001**: 90% code coverage for all microservices
- **TEST-002**: Comprehensive testing of business logic components
- **TEST-003**: Database access layer testing with test doubles
- **TEST-004**: API endpoint testing with various input scenarios
- **TEST-005**: Integration testing between microservices

#### 11.1.2 Mobile Application Testing
- **TEST-006**: Cross-platform testing on iOS and Android devices
- **TEST-007**: GPS accuracy testing in various environments
- **TEST-008**: Offline functionality testing and sync validation
- **TEST-009**: Battery usage optimization testing
- **TEST-010**: Camera and photo capture testing

### 11.2 Performance Testing

#### 11.2.1 Load Testing
- **TEST-011**: Support 5000 concurrent mobile connections
- **TEST-012**: API response time ≤200ms under normal load
- **TEST-013**: Database performance testing with projected data volumes
- **TEST-014**: Real-time location update performance testing
- **TEST-015**: File upload performance testing for photos/documents

#### 11.2.2 Stress Testing
- **TEST-016**: System behavior under 150% of expected load
- **TEST-017**: Memory leak detection during extended operation
- **TEST-018**: Database connection pool exhaustion testing
- **TEST-019**: Network failure recovery testing
- **TEST-020**: Graceful degradation testing

### 11.3 Security Testing

#### 11.3.1 Authentication and Authorization Testing
- **TEST-021**: JWT token security and expiration testing
- **TEST-022**: Role-based access control validation
- **TEST-023**: Session management and timeout testing
- **TEST-024**: Multi-factor authentication testing
- **TEST-025**: Password policy enforcement testing

#### 11.3.2 Data Security Testing
- **TEST-026**: Encryption validation for sensitive data
- **TEST-027**: SQL injection and XSS vulnerability testing
- **TEST-028**: API security testing with invalid inputs
- **TEST-029**: Location spoofing detection testing
- **TEST-030**: Data breach simulation and response testing

### 11.4 Integration Testing

#### 11.4.1 MINOP System Integration
- **TEST-031**: Employee data synchronization testing
- **TEST-032**: Attendance data integration validation
- **TEST-033**: Authentication system integration testing
- **TEST-034**: Report integration testing
- **TEST-035**: Database consistency validation

#### 11.4.2 External API Integration
- **TEST-036**: WhatsApp API message delivery testing
- **TEST-037**: Razorpay payment integration testing
- **TEST-038**: Google Maps API integration testing
- **TEST-039**: Weather API integration testing
- **TEST-040**: SMS gateway failover testing

---

## 12. Deployment & Maintenance

### 12.1 Deployment Architecture

#### 12.1.1 Container Orchestration
- **Kubernetes deployment** with auto-scaling capabilities
- **Docker containers** for microservices with health checks
- **Helm charts** for deployment configuration management  
- **Blue-green deployment** strategy for zero-downtime updates
- **Canary releases** for gradual feature rollouts

#### 12.1.2 Environment Strategy
- **Development**: Local development with Docker Compose
- **Staging**: Production-like environment for integration testing
- **UAT**: User acceptance testing environment
- **Production**: High-availability production deployment
- **DR**: Disaster recovery environment in different region

### 12.2 CI/CD Pipeline

#### 12.2.1 Continuous Integration
```yaml
# Azure DevOps Pipeline Example
trigger:
  branches:
    include:
      - main
      - develop

stages:
- stage: Build
  jobs:
  - job: BuildAndTest
    steps:
    - task: DotNetCoreCLI@2
      displayName: 'Build Solution'
      inputs:
        command: 'build'
        projects: '**/*.csproj'
    
    - task: DotNetCoreCLI@2
      displayName: 'Run Unit Tests'
      inputs:
        command: 'test'
        projects: '**/*Tests.csproj'
        arguments: '--collect:"XPlat Code Coverage"'
```

#### 12.2.2 Deployment Pipeline
- **Automated testing** before deployment
- **Infrastructure as Code** with Terraform
- **Database migration** automation
- **Configuration management** with environment-specific values
- **Rollback capability** for failed deployments

### 12.3 Monitoring and Observability

#### 12.3.1 Application Monitoring
- **Application Insights** for performance monitoring
- **ELK Stack** for centralized logging
- **Prometheus/Grafana** for metrics and alerting
- **Health check endpoints** for all services
- **Custom dashboards** for business metrics

#### 12.3.2 Infrastructure Monitoring
- **Azure Monitor** for cloud infrastructure
- **Network monitoring** for connectivity issues
- **Database performance** monitoring
- **Storage utilization** tracking
- **Security event** monitoring and alerting

### 12.4 Maintenance Procedures

#### 12.4.1 Regular Maintenance
- **Weekly automated backups** with restoration testing
- **Monthly security updates** and patches
- **Quarterly performance optimization** reviews
- **Database maintenance** and optimization
- **Log rotation** and cleanup procedures

#### 12.4.2 Incident Response
- **24/7 monitoring** with automated alerting
- **Incident escalation** procedures
- **Mean Time to Recovery (MTTR)** target of 4 hours
- **Post-incident review** and improvement process
- **Communication plan** for user notification

---

## Conclusion

This Software Requirements Specification document provides a comprehensive blueprint for integrating Field Scene as a module within the existing MINOP HRMS system. The solution combines modern microservice architecture with seamless frontend integration to deliver a robust field workforce management platform.

### Key Success Factors:
1. **Seamless Integration**: Native integration with existing MINOP system ensures consistent user experience
2. **Scalable Architecture**: Microservice-based backend can scale independently based on demand  
3. **Mobile-First Design**: Progressive web app optimized for field employee workflows
4. **Indian Market Focus**: Localized features including WhatsApp integration and Razorpay payments
5. **Enterprise Security**: Comprehensive security measures including encryption and compliance

### Next Steps:
1. **Stakeholder Review**: Review and approval of requirements by all stakeholders
2. **Technical Design**: Detailed technical design and API specifications
3. **Development Planning**: Sprint planning and resource allocation
4. **Proof of Concept**: Development of core features prototype
5. **Implementation**: Phased development and deployment approach

This document serves as the foundation for the Field Scene project and will be updated throughout the development lifecycle to reflect any changes or refinements in requirements.

---

**Document Control**
- **Version**: 1.0
- **Last Updated**: January 08, 2025
- **Next Review**: February 08, 2025
- **Approved By**: [To be filled during review process]
- **Distribution**: Project Team, Stakeholders, Development Team