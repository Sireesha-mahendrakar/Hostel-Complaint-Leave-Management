# Hostel Complaint and Leave Management System

## Project Overview
The Hostel Complaint and Leave Management System is developed using Salesforce to manage student details, hostel complaints, and leave requests efficiently.

## Objectives
- Maintain student information.
- Allow hostel complaints to be recorded and tracked.
- Manage student leave requests.
- Automate default status assignment.
- Monitor activities through reports and dashboards.

## Modules

### 1. Student Management
Stores student name, email, phone number, room number, and department.

### 2. Complaint Management
Stores complaint category, description, student details, and complaint status.

Complaint statuses:
- New
- In Progress
- Resolved
- Rejected

### 3. Leave Request Management
Stores leave start date, end date, reason, student details, and request status.

Leave statuses:
- Pending
- Approved
- Rejected

## Automation
Two Salesforce Record-Triggered Flows are implemented:
- Complaint Flow: Automatically sets the default complaint status to New.
- Leave Request Flow: Automatically sets the default leave status to Pending.

## Reports and Dashboard
Created reports:
- Hostel Complaint Report
- Hostel Leave Request Report

Created dashboard:
- Hostel Management Dashboard

The dashboard displays complaint and leave request status summaries using charts.

## Technologies Used
- Salesforce
- Salesforce Objects and Fields
- Record-Triggered Flows
- Reports and Dashboards

## Testing
Both automation flows were tested by creating records without entering a status. The system automatically assigned the expected default statuses.

## Conclusion
This project provides a centralized way to manage hostel student information, complaints, and leave requests using Salesforce automation and reporting features.
