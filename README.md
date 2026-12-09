# Oracle Fusion Cloud SCM – Inventory Management & Analytics

An implementation-based learning project demonstrating inventory management, inventory control, Min-Max Planning, OTBI analytics, automated alerts, and application customization using Oracle Fusion Cloud SCM.

## Project Overview

This project simulates the implementation of Oracle Fusion Cloud SCM for a consumer products organization, XYZ Consumer Products Ltd.

The objective is to establish an inventory facility, manage inventory transactions, control stock movements, identify replenishment requirements, and improve business visibility through OTBI reports and Application Composer customizations.

## Business Scenario

XYZ Consumer Products Ltd. wants to improve its inventory management processes and supply chain visibility.

The key business requirements include:

- Managing inventory receipts and issues.
- Reserving inventory for business requirements.
- Managing inventory movements and transfers.
- Restricting unauthorized inventory transactions.
- Maintaining appropriate stock levels.
- Monitoring sales orders through reports and dashboards.
- Automating high-value sales order notifications.

## Technologies & Oracle Fusion Areas

- Oracle Fusion Cloud SCM
- Inventory Management
- Oracle Transactional Business Intelligence (OTBI)
- Application Composer
- Groovy
- SCM Foundations

## Implementation Modules

| Area | Implementation |
|---|---|
| Organizational Setup | Location, Business Unit, Inventory Organization |
| Inventory Setup | Subinventory and Item creation |
| Inventory Transactions | Miscellaneous Receipt and Issue |
| Inventory Operations | Reservations and Movement Requests |
| Inventory Control | Material Status and Subinventory Transfer |
| Inventory Planning | Min-Max Planning at Subinventory Level |
| Reporting | OTBI Sales Order Analysis |
| Automation | OTBI Agents and PDF Email Alerts |
| Dashboards | Interactive Sales Order Dashboard |
| Extensibility | Dependent Choice Lists and Dynamic Links |
| Custom Objects | Call Log Object and Custom Fields |
| Groovy Automation | Automatic Call Log creation using Object Function and Action |
| Security | Application Composer Role Permissions |

## Key Implementation Details

### 1. Organizational Setup
- Created the required Location.
- Configured the Business Unit.
- Created the Inventory Organization and associated the required location.

### 2. Inventory Management
- Created a Subinventory and Item.
- Performed Miscellaneous Issue and Receipt transactions.
- Created and verified Inventory Reservations.
- Created Movement Requests and generated Pick Slips.

### 3. Inventory Control
- Created a Material Status.
- Configured allowed and restricted transaction types.
- Assigned the material status to a subinventory.
- Tested the restricted transaction scenario.

### 4. Min-Max Planning
- Defined minimum and maximum inventory quantities.
- Executed Min-Max Planning at the subinventory level.
- Reviewed planning results and replenishment requirements.

### 5. OTBI Reporting & Analytics
- Created Sales Order Customer and Order Overview analysis.
- Applied filters and selection steps.
- Used prompts, sections and calculated measures.
- Created sales order organization analysis.

### 6. Automated Monitoring
- Created a high-value sales order analysis.
- Configured an OTBI Agent with a row-count condition.
- Scheduled the Agent to run weekly on Friday.
- Configured PDF-based email alerts.

### 7. Interactive Dashboard
- Applied conditional formatting.
- Created a bar graph using Order and Status Code.
- Configured Master-Detail interaction.
- Combined multiple analyses into a dashboard.

### 8. Application Composer
- Created dependent choice lists.
- Configured dependencies between Business Unit, Department and Location.
- Created a dynamic link using starting and ending locations.
- Created a custom Call Log object with fields and page layouts.
- Configured role permissions.

### 9. Groovy Automation
- Created an object function to generate a Call Log.
- Configured an application action to invoke the function.
- Tested automatic Call Log creation from a Quality Issue.

## Project Workflow

1. Organizational Setup
2. Inventory Configuration
3. Inventory Transactions
4. Inventory Control
5. Min-Max Planning
6. OTBI Analysis
7. Interactive Dashboard
8. Automated Alerts
9. Application Composer
10. Groovy Automation

## Project Documentation

The detailed capstone document contains the business scenario, implementation explanations and screenshots for the configurations and activities performed.

**Documentation:** `Capstone_Project.docx`
- [Configuration Guide](Configuration/Project_Configuration_Guide.md)
- [Inventory Test Cases](Test_Cases/Inventory_Test_Cases.md)
- [Capstone Project](Documentation/Capstone_Project.pdf)

## Learning Outcomes

- Understanding Oracle Fusion SCM Inventory Management processes.
- Performing and validating inventory transactions.
- Understanding inventory controls and replenishment planning.
- Creating OTBI analyses, dashboards and Agents.
- Customizing Oracle Fusion applications using Application Composer.
- Understanding Groovy-based business process automation.

## Author

**Veda Reddy**  
B.Tech – Computer Science and Engineering

GitHub: https://github.com/Vedareddy2324
