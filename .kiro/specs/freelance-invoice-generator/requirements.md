# Requirements Document

## Introduction

The Freelance Invoice Generator is a single-purpose web application designed to solve one specific problem: enabling freelancers to create clean, professional invoices quickly without complex tools like Excel or accounting software. The application provides a simple interface where users can input client details and line items, then instantly generate a neat invoice they can download or print.

## Glossary

- **Invoice Generator**: The web application system that creates invoices
- **Freelancer**: The user creating the invoice for their services
- **Client**: The recipient of the invoice who will pay for services
- **Line Item**: A single row representing a service or product with description, quantity, rate, and optional tax
- **Subtotal**: The sum of all line items before tax
- **Grand Total**: The final amount including all taxes
- **Invoice Preview**: The formatted, printable view of the invoice

## Requirements

### Requirement 1

**User Story:** As a freelancer, I want to input my business details once, so that they appear on the invoice professionally.

#### Acceptance Criteria

1. WHEN a freelancer enters their name, email, phone, and address THEN the Invoice Generator SHALL display these details in the invoice preview
2. WHEN the freelancer details are updated THEN the Invoice Generator SHALL reflect changes in the invoice preview immediately
3. THE Invoice Generator SHALL validate that the freelancer name field is not empty before allowing print
4. THE Invoice Generator SHALL accept standard email format for the freelancer email field
5. THE Invoice Generator SHALL accept multi-line text for the freelancer address field

### Requirement 2

**User Story:** As a freelancer, I want to input client details, so that the invoice is addressed to the correct recipient.

#### Acceptance Criteria

1. WHEN a freelancer enters client name, email, and address THEN the Invoice Generator SHALL display these details in the invoice preview
2. WHEN the client details are updated THEN the Invoice Generator SHALL reflect changes in the invoice preview immediately
3. THE Invoice Generator SHALL validate that the client name field is not empty before allowing print
4. THE Invoice Generator SHALL accept standard email format for the client email field
5. THE Invoice Generator SHALL accept multi-line text for the client address field

### Requirement 3

**User Story:** As a freelancer, I want to set invoice metadata, so that each invoice is uniquely identified and dated.

#### Acceptance Criteria

1. WHEN a freelancer enters an invoice number THEN the Invoice Generator SHALL display it prominently in the invoice preview
2. WHEN a freelancer selects an issue date THEN the Invoice Generator SHALL display it in the invoice preview
3. WHEN a freelancer selects a due date THEN the Invoice Generator SHALL display it in the invoice preview
4. THE Invoice Generator SHALL validate that invoice number is not empty before allowing print
5. THE Invoice Generator SHALL validate that issue date and due date are provided before allowing print

### Requirement 4

**User Story:** As a freelancer, I want to add multiple line items with descriptions, quantities, and rates, so that I can itemize my services.

#### Acceptance Criteria

1. WHEN a freelancer clicks "Add Line Item" THEN the Invoice Generator SHALL create a new row with fields for description, quantity, rate, and tax percentage
2. WHEN a freelancer enters line item details THEN the Invoice Generator SHALL calculate the line total as quantity multiplied by rate
3. WHEN a freelancer enters a tax percentage for a line item THEN the Invoice Generator SHALL calculate the tax amount as line total multiplied by tax percentage divided by 100
4. WHEN a freelancer clicks "Remove" on a line item THEN the Invoice Generator SHALL delete that row and recalculate totals
5. THE Invoice Generator SHALL allow at least 20 line items to be added

### Requirement 5

**User Story:** As a freelancer, I want to see automatic calculations, so that I don't have to manually compute totals.

#### Acceptance Criteria

1. WHEN line item values change THEN the Invoice Generator SHALL recalculate the subtotal as the sum of all line totals
2. WHEN line item tax percentages are provided THEN the Invoice Generator SHALL calculate individual line taxes
3. WHEN any line item changes THEN the Invoice Generator SHALL recalculate the grand total as the sum of all line totals plus all line taxes
4. THE Invoice Generator SHALL update all calculations immediately as the user types
5. THE Invoice Generator SHALL display monetary values with two decimal places

### Requirement 6

**User Story:** As a freelancer, I want to see a live preview of my invoice, so that I know exactly how it will look when printed.

#### Acceptance Criteria

1. WHEN any form field is updated THEN the Invoice Generator SHALL update the invoice preview in real-time
2. THE Invoice Generator SHALL display the invoice preview in a professional format with clear sections
3. THE Invoice Generator SHALL highlight the grand total amount prominently
4. THE Invoice Generator SHALL organize the preview with sections for freelancer details, client details, invoice metadata, line items, and totals
5. WHEN viewed on desktop THEN the Invoice Generator SHALL display the form on the left and preview on the right

### Requirement 7

**User Story:** As a freelancer, I want to print or save my invoice as PDF, so that I can send it to my client.

#### Acceptance Criteria

1. WHEN a freelancer clicks "Print / Save as PDF" THEN the Invoice Generator SHALL trigger the browser print dialog
2. WHEN printing THEN the Invoice Generator SHALL hide the form and show only the invoice preview
3. WHEN required fields are empty THEN the Invoice Generator SHALL display validation messages and prevent printing
4. WHEN the print dialog is closed THEN the Invoice Generator SHALL restore the normal view with form and preview
5. THE Invoice Generator SHALL format the printed invoice to fit standard paper sizes

### Requirement 8

**User Story:** As a freelancer, I want to reset the invoice form, so that I can quickly start creating a new invoice.

#### Acceptance Criteria

1. WHEN a freelancer clicks "Reset Invoice" THEN the Invoice Generator SHALL clear all form fields
2. WHEN the form is reset THEN the Invoice Generator SHALL remove all line items except one empty row
3. WHEN the form is reset THEN the Invoice Generator SHALL clear the invoice preview
4. WHEN the form is reset THEN the Invoice Generator SHALL reset all calculated totals to zero
5. THE Invoice Generator SHALL prompt for confirmation before resetting to prevent accidental data loss

### Requirement 9

**User Story:** As a freelancer using a mobile device, I want a responsive layout, so that I can create invoices on any device.

#### Acceptance Criteria

1. WHEN viewed on mobile devices THEN the Invoice Generator SHALL stack the form above the preview vertically
2. WHEN viewed on desktop THEN the Invoice Generator SHALL display the form and preview side by side
3. THE Invoice Generator SHALL ensure all form fields are easily tappable on touch devices
4. THE Invoice Generator SHALL ensure text is readable without zooming on mobile devices
5. THE Invoice Generator SHALL maintain functionality across different screen sizes

### Requirement 10

**User Story:** As a freelancer, I want basic form validation, so that I don't create incomplete invoices.

#### Acceptance Criteria

1. WHEN required fields are empty and print is attempted THEN the Invoice Generator SHALL display clear error messages
2. WHEN email fields contain invalid formats THEN the Invoice Generator SHALL display validation warnings
3. WHEN numeric fields contain non-numeric values THEN the Invoice Generator SHALL prevent invalid input or show errors
4. WHEN pressing Enter in a line item field THEN the Invoice Generator SHALL not submit the form accidentally
5. THE Invoice Generator SHALL indicate which fields are required with visual markers

### Requirement 11

**User Story:** As a freelancer, I want a clean and professional design, so that my invoices look trustworthy.

#### Acceptance Criteria

1. THE Invoice Generator SHALL use a soft blue and gray color theme
2. THE Invoice Generator SHALL use clear section headings for "Your Details", "Client Details", "Invoice Items", and "Summary"
3. THE Invoice Generator SHALL use appropriate spacing and typography for readability
4. THE Invoice Generator SHALL display monetary amounts in a clear, prominent format
5. THE Invoice Generator SHALL maintain a professional appearance in both screen and print views
