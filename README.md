# oracle-fusion-cloud-SCM-project
Oracle Fusion Cloud SCM Inventory Management implementation covering inventory operations, Min-Max Planning, OTBI analytics, automated alerts, and Application Composer customization.
# Oracle Fusion Cloud SCM – Inventory Management & Analytics Implementation

## Project Overview

This project demonstrates an implementation-based learning project using **Oracle Fusion Cloud Supply Chain Management (SCM)** for a simulated consumer products organization.

The project focuses on configuring inventory management processes, maintaining inventory control, implementing inventory planning, developing OTBI analytics, automating business monitoring, and extending the application using Application Composer and Groovy.

## Business Scenario

**XYZ Consumer Products Ltd.** is establishing a new inventory facility and wants to improve its inventory management and supply chain visibility using Oracle Fusion Cloud SCM.

The business requires capabilities for:

* Inventory receipts and issues
* Inventory reservations
* Inventory movements and transfers
* Stock-level monitoring
* Transaction control
* Inventory replenishment
* Sales order visibility
* Automated monitoring of high-value orders
* Application customization and process automation

## Objectives

* Configure the required Location, Business Unit, and Inventory Organization.
* Perform inventory transactions and validate inventory updates.
* Manage inventory reservations and movement requests.
* Control inventory transactions using Material Status.
* Configure Min-Max Planning at the subinventory level.
* Develop OTBI analyses and interactive dashboards.
* Configure automated monitoring for high-value sales orders.
* Customize Fusion applications using Application Composer.
* Implement business-process automation using Groovy.

## Oracle Fusion SCM Areas

* SCM Foundations
* Inventory Management
* Procurement
* Order Management
* OTBI / SCM Reporting & Analytics
* Application Composer
* Groovy Scripting
* REST API Fundamentals
* FBDI Fundamentals
* Oracle Integration Cloud concepts
* Extensibility

## Implementation Modules

| Area                 | Implementation                                  |
| -------------------- | ----------------------------------------------- |
| Organizational Setup | Location, Business Unit, Inventory Organization |
| Inventory            | Subinventory, Item, Transactions                |
| Inventory Operations | Receipt, Issue, Reservation, Movement Request   |
| Inventory Control    | Material Status, Subinventory Transfer          |
| Planning             | Min-Max Planning                                |
| Analytics            | OTBI Sales Order Analysis                       |
| Automation           | OTBI Agent and Alerts                           |
| Dashboard            | Interactive Sales Order Dashboard               |
| Extensibility        | Application Composer                            |
| Customization        | Dependent Choice Lists, Dynamic Links           |
| Custom Objects       | Call Log                                        |
| Automation           | Groovy Object Function and Action               |
| Security             | Application Composer Role Permissions           |

## Key Implementation Work

### 1. Organizational Structure

Configured the organizational foundation required for inventory management, including Location, Business Unit, and Inventory Organization.

### 2. Inventory Management

Performed and validated:

* Miscellaneous Receipt
* Miscellaneous Issue
* Inventory Reservation
* Movement Request
* Subinventory Transfer

### 3. Inventory Control

Configured Material Status to control permitted and restricted inventory transactions.

### 4. Inventory Planning

Configured Min-Max Planning at the subinventory level to identify replenishment requirements.

### 5. OTBI Analytics

Created Sales Order analyses using customer, order, business unit, location, status, and order amount information.

Implemented filters, prompts, selection steps, sections, groups, and calculated items.

### 6. Automated Monitoring

Configured an OTBI Agent to monitor high-value open sales orders and generate automated PDF-based notifications.

### 7. Application Customization

Used Application Composer to configure:

* Dependent Choice Lists
* Dynamic Links
* Custom Call Log Object
* Custom Fields
* Layouts
* Actions
* Security

### 8. Groovy Automation

Implemented Groovy-based automation to create a Call Log from a Quality Issue using an object function and application action.

## Project Flow

```text
Organizational Setup
        ↓
Inventory Configuration
        ↓
Inventory Transactions
        ↓
Inventory Control
        ↓
Min-Max Planning
        ↓
OTBI Analysis
        ↓
Dashboard
        ↓
Automated Alerts
        ↓
Application Composer
        ↓
Groovy Automation
```

## Tools & Technologies

**Oracle:** Oracle Fusion Cloud SCM, Inventory Management, OTBI, Application Composer

**Technical:** Groovy, REST API, FBDI, Oracle Integration Cloud concepts

**Data & Programming:** SQL, Python, MySQL

## Project Outcome

The project demonstrates how Oracle Fusion Cloud SCM can be configured to support inventory operations, inventory control, replenishment planning, supply chain analytics, automated monitoring, and application extensibility within a single business scenario.

## Documentation

Detailed configuration notes, screenshots, and implementation documentation are maintained in the repository.

## Author

**Veda Reddy**

B.Tech – Computer Science and Engineering
