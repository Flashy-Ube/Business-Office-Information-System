# Business Office Information System (BOIS)

## Overview

The Business Office Information System (BOIS) is a simulated enterprise-level information system designed to replicate core administrative and financial operations within a higher-education business office environment.

The system models end-to-end workflows across purchasing, cashiering, user access management, operational reporting, and IT service support. It integrates relational data modeling, structured reporting, business process documentation, and access governance practices to reflect real-world business systems operations.

This project demonstrates applied capabilities in database design, business analysis, reporting, and operational documentation aligned with business systems analyst responsibilities.

---

## Objectives

The purpose of BOIS is to simulate how a real business office operates by enabling:

* Structured purchase request processing and vendor management
* Student payment tracking and revenue reporting
* Operational ticketing and support workflows
* User account provisioning and access control oversight
* Business reporting and executive decision support
* Security and access auditing practices
* Documentation of standardized business processes

---

## System Architecture

BOIS is built using a relational database model supported by SQL-based reporting and external visualization tools.

### Core Components

* **Relational Database (PostgreSQL)**
  Stores transactional and reference data for users, departments, vendors, purchases, payments, tickets, and access permissions.

* **SQL Reporting Layer**
  Provides structured queries for financial, operational, and security-related reporting.

* **Business Intelligence Layer (Power BI)**
  Visualizes key performance indicators (KPIs), trends, and operational metrics.

* **Process Documentation Layer**
  Defines standardized workflows for purchasing, access requests, and ticket resolution.

* **Audit & Compliance Layer**
  Supports periodic access reviews, inactivity checks, and permission validation.

---

## Data Domains

### 1. Organizational Structure

* Departments
* Users and roles

### 2. Procurement

* Purchase Requests
* Vendors
* Approval workflows

### 3. Financial Operations

* Student Payments
* Revenue tracking and categorization

### 4. Service Management

* Help Desk Tickets
* Incident categorization and resolution tracking

### 5. Access Control

* User permissions
* System access assignments
* Security audit tracking

---

## Key Dashboards

### Executive Dashboard

Provides high-level organizational visibility:

* Total revenue collected
* Total purchase spend
* Active operational issues
* User activity trends

### Purchasing Dashboard

Focuses on procurement operations:

* Vendor spending distribution
* Purchase request volume and status
* Department-level spending behavior

### Operations Dashboard

Focuses on service and system health:

* Ticket volume and resolution trends
* Open vs closed issues
* User activity and system usage patterns

---

## Business Processes Modeled

### Purchase Request Workflow

Employee submission → Manager approval → Purchasing review → Vendor fulfillment → Payment processing → Closure

### User Access Provisioning Workflow

Department request → Supervisor approval → System review → Account creation → Permission assignment → Audit verification

### Ticket Management Workflow

Issue reported → Ticket created → Assignment → Resolution → User validation → Closure

---

## Reporting Capabilities

The system includes SQL-based reporting for:

* Revenue trend analysis (monthly/annual)
* Vendor spending distribution
* Departmental procurement activity
* Open and aging operational tickets
* Inactive user identification
* Access privilege auditing

---

## Security & Governance

BOIS incorporates basic security and governance controls including:

* Identification of privileged accounts
* Detection of inactive users (90+ days)
* Review of excessive or inappropriate access permissions
* Operational risk visibility through system usage patterns

These controls simulate internal audit and compliance review functions common in enterprise environments.

---

## Testing & Validation

The system includes structured validation of core business operations:

* Purchase request creation and approval workflows
* Reporting accuracy validation
* Access provisioning verification
* Ticket lifecycle testing
* Data integrity checks across relational tables

---

## Change Management

All system modifications are documented through controlled change tracking, including:

* Versioned release notes
* Feature additions and updates
* Issue resolution tracking
* System enhancement history

---

## Technologies Used

* PostgreSQL (Relational Database)
* SQL (Data Querying and Reporting)
* Power BI (Data Visualization)
* Draw.io (Process Mapping)
* Excel (Project Tracking and Testing Documentation)
* GitHub (Version Control and Documentation Hosting)

---

## Project Significance

This system demonstrates applied understanding of business systems operations including:

* Data modeling and relational design
* Business process analysis
* Operational reporting and analytics
* IT service and support workflows
* Security and access governance
* Documentation and change control practices

---

## Author

Developed as a business systems simulation project focused on higher-education administrative operations and enterprise reporting workflows.
