# Oracle Fusion SCM – Project Configuration Guide

## 1. Project Overview

**Project:** End-to-End Supply Chain Implementation & Analytics using Oracle SCM Cloud  
**Platform:** Oracle Fusion SCM Cloud  
**Organization Scenario:** XYZ Consumer Products Ltd.

This guide documents the configurations and activities performed as part of the Oracle Fusion SCM capstone project.

## 2. Organizational Setup

### 2.1 Location
- Created a location named `SCM06 Location`.
- Configured the required location details for the inventory organization.

**Purpose:** Establishes the location required for organizational and inventory setup.

### 2.2 Business Unit
- Created the required Business Unit.
- Configured the necessary Business Unit details for business transactions.

**Purpose:** Establishes the business organizational structure used for transactions and reporting.

### 2.3 Inventory Organization
- Created the required Inventory Organization.
- Associated the required location.

**Purpose:** Provides the organizational structure for managing inventory.

## 3. Inventory Configuration

### 3.1 Requisition Preferences
- Configured the required Requisition Preferences.
- Verified the preferences.

### 3.2 Subinventory
- Created subinventory `06SUB`.

**Purpose:** Provides a logical inventory storage area within the inventory organization.

### 3.3 Item
- Created item `Item_Veda_06`.
- Enabled the item.
- Assigned it to the required Inventory Organization.

**Purpose:** Makes the item available for inventory-related activities.

## 4. Inventory Transactions

### 4.1 Miscellaneous Issue
- Opened the Miscellaneous Issue transaction.
- Entered the required item and quantity details.
- Reviewed and submitted the transaction.

**Purpose:** Records an inventory issue that reduces available stock.

### 4.2 Miscellaneous Receipt
- Performed a Miscellaneous Receipt for item `AS00104`.
- Entered a quantity of 10.
- Reviewed the item quantity and verified available inventory.

**Purpose:** Records an inventory receipt that increases stock.

### 4.3 Inventory Reservation
- Selected item `SB4751105`.
- Entered the reservation quantity.
- Created and verified the reservation.

**Purpose:** Reserves inventory for a requirement so that the required quantity can be allocated.

### 4.4 Movement Request
- Entered the item, quantity, source and destination details.
- Reviewed the movement request and its lines.
- Generated the Movement Request Pick Slip.

**Purpose:** Initiates and tracks the movement of inventory between locations or subinventories.

## 5. Material Status Control

- Created material status `06 Material Status`.
- Configured transaction types as allowed or disallowed.
- Created a new subinventory and assigned the material status.
- Attempted a restricted transaction and verified the restriction.

**Purpose:** Controls which inventory transactions are permitted for inventory assigned to a particular material status.

## 6. Min-Max Planning

- Defined minimum and maximum inventory levels.
- Executed Min-Max Planning at the subinventory level.
- Reviewed planning results and replenishment requirements.

**Purpose:** Helps identify when inventory needs replenishment based on configured stock limits.

## 7. OTBI Reporting and Analytics

### 7.1 Sales Order – Customer and Order Overview
- Used the `Order Management – Order Headers Real Time` subject area.
- Created an analysis using selected columns and filters.
- Applied Selection Steps to restrict Business Units and exclude customer `apex`.

### 7.2 Sales Order Organization
- Configured Status Code as a Table Prompt.
- Used Business Unit as Sections.
- Calculated Average Order Value using the average function for the last 10 years.

**Purpose:** Provides visibility into sales order information and supports analysis by organizational and order attributes.

## 8. OTBI Agent and Automated Alert

- Created a high-value order analysis for Open and Closed orders with an amount greater than 100000.
- Configured an OTBI Agent condition using Row Count greater than 0.
- Scheduled the Agent to run weekly on Friday.
- Created an alert and generated an email with a PDF attachment.

**Purpose:** Automates monitoring and notification for orders matching the defined analysis criteria.

## 9. Interactive Sales Order Dashboard

- Applied conditional formatting to Order and Amount columns using green and red formatting.
- Created a 3D-style bar graph using Order and Status Code.
- Configured Master-Detail interaction on Status Code.
- Used Status Code as a Table Prompt and configured the matching Event Channel.
- Added three analyses in separate dashboard sections.
- Exported the dashboard as a PDF.

**Purpose:** Combines sales order analyses into an interactive reporting view.

## 10. Application Composer Customization

### 10.1 Dependent Choice Lists
- Created fixed choice lists for Business Units, Departments and Locations.
- Configured Business Unit-to-Department dependency:
  - Home Appliances
  - Industrial Equipment
- Configured Department-to-Location dependency:
  - Product Development
  - Mechanical Engineering
  - Sales
  - Marketing
- Created the proposal layout `Department Locations 06`.
- Validated the configuration from Product Management.

### 10.2 Dynamic Link
- Created fixed choice list `Starting Location 06` with Pleasanton.
- Created fixed choice list `Ending Location 06` with Rocklin.
- Created dynamic link `Map Route 06`.
- Configured the Quality Issue page to display the starting location, ending location and map route fields.
- Tested the selection using Pleasanton as the starting location and Rocklin as the ending location.

### 10.3 Custom Call Log Object
- Created custom object `Call log 06`.
- Created field `Call Notes 06` as a Long Text field.
- Created field `Call Type 06` as a Fixed Choice List using the required Call Type lookup.
- Configured the page and detail layouts to display Call Type, Call Notes and attachments.
- Configured Data Steward Manager role permissions: Create, Change History, Read, Update and Delete.
- Tested the Call Log using Request as the Call Type and entered Call Notes.

### 10.4 Groovy-Based Automation
- Created object function `newCallLog06`.
- Created action `Call Log 06` to invoke the object function.
- Created Quality Issue layout `Call Log Layout 06`.
- Added and tested the Create Call Log action from the Quality Issue page.
- Verified that a new Call Log was created in the Call Logs workspace with a Log Title matching the Quality Issue name.

## 11. Summary

The project demonstrates organizational setup, inventory transactions, inventory control, Min-Max Planning, OTBI reporting and alerts, dashboard configuration, and Application Composer customization with Groovy-based automation.

**Note:** This guide records the activities described in the capstone documentation. Refer to the capstone screenshots for the corresponding configuration evidence.
