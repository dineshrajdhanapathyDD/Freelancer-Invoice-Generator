# Implementation Plan

- [x] 1. Create HTML structure and basic styling


  - Create single `index.html` file with semantic HTML5 structure
  - Add form section with all input fields (freelancer details, client details, invoice metadata)
  - Add preview section with invoice layout structure
  - Implement CSS Grid for two-column layout (form left, preview right)
  - Add soft blue and gray color theme using CSS custom properties
  - Implement responsive design with mobile breakpoint at 768px (stacked layout)
  - Add print media query to hide form and show only preview
  - _Requirements: 1.1, 2.1, 3.1, 6.2, 6.4, 6.5, 9.1, 9.2, 11.1, 11.2_

- [x] 2. Implement line items dynamic table


  - Create initial line item row with description, quantity, rate, tax% inputs
  - Add "Add Line Item" button functionality to create new rows
  - Add "Remove" button for each row (disabled for last remaining row)
  - Implement event delegation for dynamically added rows
  - Add line total display (read-only) for each row
  - _Requirements: 4.1, 4.4, 4.5_

- [x] 3. Implement calculation functions


  - Create `calculateLineTotal(quantity, rate)` function
  - Create `calculateLineTax(lineTotal, taxPercent)` function
  - Create `calculateSubtotal(lineItems)` function to sum all line totals
  - Create `calculateGrandTotal(lineItems)` function to sum line totals and taxes
  - Create `formatMoney(value)` function to format to 2 decimal places
  - _Requirements: 4.2, 4.3, 5.1, 5.2, 5.3, 5.5_

- [ ]* 3.1 Write property test for line total calculation
  - **Property 5: Line total calculation**
  - **Validates: Requirements 4.2**

- [ ]* 3.2 Write property test for line tax calculation
  - **Property 6: Line tax calculation**
  - **Validates: Requirements 4.3, 5.2**

- [ ]* 3.3 Write property test for subtotal calculation
  - **Property 7: Subtotal calculation**
  - **Validates: Requirements 5.1**

- [ ]* 3.4 Write property test for grand total calculation
  - **Property 8: Grand total calculation**
  - **Validates: Requirements 5.3**

- [ ]* 3.5 Write property test for monetary formatting
  - **Property 9: Monetary formatting**
  - **Validates: Requirements 5.5**

- [x] 4. Implement real-time preview updates


  - Add event listeners to all form inputs (input, change events)
  - Create `updatePreview()` function to sync form data to preview DOM
  - Update freelancer details section in preview
  - Update client details section in preview
  - Update invoice metadata (number, dates) in preview
  - Update line items table in preview
  - Update totals (subtotal, tax, grand total) in preview
  - Ensure updates happen immediately as user types
  - _Requirements: 1.1, 1.2, 2.1, 2.2, 3.1, 3.2, 3.3, 5.4, 6.1_

- [ ]* 4.1 Write property test for real-time preview updates
  - **Property 2: Real-time preview updates**
  - **Validates: Requirements 1.2, 2.2, 5.4, 6.1**

- [ ]* 4.2 Write property test for form data appears in preview
  - **Property 1: Form data appears in preview**
  - **Validates: Requirements 1.1, 2.1, 3.1, 3.2, 3.3**

- [x] 5. Implement validation functions


  - Create `validateRequiredFields()` function to check all required fields
  - Check freelancer name is not empty/whitespace
  - Check client name is not empty/whitespace
  - Check invoice number is not empty/whitespace
  - Check issue date and due date are provided
  - Create `validateEmail(email)` function for email format validation
  - Display inline error messages for validation failures
  - _Requirements: 1.3, 1.4, 2.3, 2.4, 3.4, 3.5, 10.1, 10.2, 10.5_

- [ ]* 5.1 Write property test for required field validation
  - **Property 3: Required field validation**
  - **Validates: Requirements 1.3, 2.3, 3.4, 3.5, 7.3, 10.1**

- [ ]* 5.2 Write property test for email format validation
  - **Property 4: Email format validation**
  - **Validates: Requirements 1.4, 2.4, 10.2**

- [x] 6. Implement print functionality


  - Add "Print / Save as PDF" button click handler
  - Call `validateRequiredFields()` before allowing print
  - If validation fails, display errors and prevent print
  - If validation passes, call `window.print()`
  - Ensure print styles hide form and show only preview
  - Test print output formatting
  - _Requirements: 7.1, 7.2, 7.3, 7.5_

- [ ]* 6.1 Write property test for print triggers browser dialog
  - **Property 12: Print triggers browser dialog**
  - **Validates: Requirements 7.1**

- [x] 7. Implement reset functionality


  - Add "Reset Invoice" button click handler
  - Display confirmation dialog using `window.confirm()`
  - If confirmed, clear all form input fields
  - Remove all line items except one empty row
  - Clear preview section
  - Reset all totals to 0.00
  - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5_

- [ ]* 7.1 Write property test for reset clears all data
  - **Property 13: Reset clears all data**
  - **Validates: Requirements 8.1, 8.2, 8.3, 8.4**

- [ ]* 7.2 Write property test for reset requires confirmation
  - **Property 14: Reset requires confirmation**
  - **Validates: Requirements 8.5**

- [x] 8. Implement form submission prevention


  - Add form submit event listener
  - Prevent default form submission behavior
  - Ensure Enter key in line item fields doesn't submit form
  - Use `event.preventDefault()` appropriately
  - _Requirements: 10.4_

- [ ]* 8.1 Write property test for Enter key doesn't submit form
  - **Property 15: Enter key doesn't submit form**
  - **Validates: Requirements 10.4**

- [x] 9. Add accessibility features


  - Associate all labels with inputs using for/id attributes
  - Add aria-label to icon buttons (Add, Remove)
  - Add aria-live region for calculation updates
  - Ensure logical tab order through form
  - Add focus styles to all interactive elements
  - Test keyboard navigation (Tab, Enter, Space)
  - _Requirements: 9.3, 10.5_

- [ ]* 9.1 Write unit tests for accessibility features
  - Test label associations
  - Test ARIA attributes
  - Test keyboard navigation
  - _Requirements: 9.3, 10.5_

- [x] 10. Polish and finalize styling


  - Refine spacing and typography for readability
  - Ensure proper color contrast (WCAG AA)
  - Highlight grand total prominently in preview
  - Add visual markers for required fields (asterisks)
  - Test responsive layout at various screen sizes
  - Verify soft blue and gray theme is applied consistently
  - _Requirements: 6.2, 6.3, 9.3, 9.4, 11.1, 11.2, 11.3, 11.4, 11.5_

- [x] 11. Checkpoint - Ensure all tests pass



  - Ensure all tests pass, ask the user if questions arise.

- [ ]* 12. Cross-browser testing
  - Test in Chrome (latest)
  - Test in Firefox (latest)
  - Test in Safari (latest)
  - Test in Edge (latest)
  - Test on iOS Safari
  - Test on Chrome Android
  - Fix any browser-specific issues
  - _Requirements: All_

- [ ]* 13. Final integration testing
  - Test complete invoice creation flow (empty to print)
  - Test adding 20+ line items
  - Test reset with fully populated form
  - Test print output on different paper sizes
  - Test with screen reader (NVDA or JAWS)
  - Verify all calculations are accurate
  - _Requirements: All_
