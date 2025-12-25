# PUBLIC WORKS PAYMENT VOUCHER Version V1

This project is an Integrated Project Management and Payment Voucher System built within Excel using VBA. It is designed to streamline the lifecycle of public or corporate works—from initial project registration to final payment—ensuring data integrity and professional reporting.

## Project Summary

The system serves as a centralized hub to track project locations (Sub-County/Ward), manage contractor contracts, and automate the calculation of payment balances. Its primary goal is to replace manual record-keeping with a secure, user-friendly interface that prevents overpayment and maintains a clear audit trail.

## Core Functional Modules

**Project Registry (Entry Form)**: Captures essential metadata including Project Name, ID, Department, and Budget Allocation. This forms the "Master List" from which all other actions pull data.

**Contractor Management**: Links specific contractors to projects, storing contract numbers and total agreed-upon sums.

**Payment Voucher Engine**: The "heart" of the system. It allows users to select a project and automatically calculates:

- Total Contract Value

- Previous Payments Made

- Outstanding Balance

- Current Due Amount (Partial or Full)

**Reporting & Document Generation**: Generates professional, printable payment vouchers and summary reports based on the stored data.

## Design & Technical Philosophy

**Professional UI**: Utilizes a Corporate Blue and Grey theme with a clean, sans-serif typography (Segoe UI) to mimic high-end enterprise software.

**Data Integrity**: Employs Modal Userforms for data entry to ensure users complete tasks without distraction, while using Modeless forms for dashboards and lookups to allow multitasking.

**Visual Customization**: Uses high-quality .png backgrounds (designed in tools like Canva) to provide a modern aesthetic that goes beyond standard Excel "grey box" forms.
