# Design Document

## Overview

The Freelance Invoice Generator is a single-page web application built entirely in one HTML file with embedded CSS and JavaScript. It provides a split-screen interface where users input invoice data on one side and see a live preview on the other. The application uses vanilla JavaScript for real-time calculations and updates, requiring no external dependencies or server-side processing.

## Architecture

### Single-File Architecture

The application follows a self-contained architecture:
- **HTML Structure**: Semantic HTML5 with two main sections (form and preview)
- **CSS Styling**: Embedded `<style>` tag with responsive design using CSS Grid and Flexbox
- **JavaScript Logic**: Embedded `<script>` tag at the bottom for DOM manipulation and calculations

### Data Flow

```
User Input → Event Listeners → Calculation Functions → DOM Update → Preview Rendering
```

1. User types in form fields
2. Event listeners capture input changes
3. Calculation functions compute totals
4. DOM is updated with new values
5. Preview section reflects changes immediately

## Components and Interfaces

### 1. Form Section

**Freelancer Details Component**
- Input fields: name (text), email (email), phone (tel), address (textarea)
- Purpose: Capture invoice sender information
- Validation: Required name and email

**Client Details Component**
- Input fields: name (text), email (email), address (textarea)
- Purpose: Capture invoice recipient information
- Validation: Required name

**Invoice Metadata Component**
- Input fields: invoice number (text), issue date (date), due date (date)
- Purpose: Unique identification and timing information
- Validation: All fields required

**Line Items Component**
- Dynamic table with rows containing:
  - Description (text input)
  - Quantity (number input, min=0, step=0.01)
  - Rate (number input, min=0, step=0.01)
  - Tax % (number input, min=0, max=100, step=0.01)
  - Calculated line total (read-only display)
  - Remove button (for rows beyond the first)
- "Add Line Item" button to create new rows
- Purpose: Itemize services/products

**Action Buttons Component**
- "Reset Invoice" button: Clears all data
- "Print / Save as PDF" button: Triggers print dialog
- Purpose: Primary actions

### 2. Preview Section

**Invoice Header**
- Displays "INVOICE" title
- Shows invoice number prominently
- Purpose: Clear document identification

**Parties Information Display**
- Freelancer details (left-aligned)
- Client details (right-aligned or below on mobile)
- Purpose: Show who is billing whom

**Invoice Dates Display**
- Issue date and due date
- Purpose: Payment timeline

**Line Items Table**
- Columns: Description, Qty, Rate, Tax, Amount
- Rows: All entered line items
- Purpose: Itemized billing

**Totals Summary**
- Subtotal: Sum of all line amounts before tax
- Tax breakdown: Individual line taxes if applicable
- Grand Total: Final amount (highlighted)
- Purpose: Clear financial summary

## Data Models

### Invoice Data Structure

```javascript
{
  freelancer: {
    name: string,
    email: string,
    phone: string,
    address: string
  },
  client: {
    name: string,
    email: string,
    address: string
  },
  metadata: {
    invoiceNumber: string,
    issueDate: string,  // YYYY-MM-DD format
    dueDate: string     // YYYY-MM-DD format
  },
  lineItems: [
    {
      description: string,
      quantity: number,
      rate: number,
      taxPercent: number  // 0-100
    }
  ],
  totals: {
    subtotal: number,
    totalTax: number,
    grandTotal: number
  }
}
```

### Line Item Calculation Model

```javascript
lineTotal = quantity * rate
lineTax = lineTotal * (taxPercent / 100)
lineGrandTotal = lineTotal + lineTax
```

### Invoice Totals Model

```javascript
subtotal = Σ(lineTotal for all items)
totalTax = Σ(lineTax for all items)
grandTotal = subtotal + totalTax
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, several properties were identified as redundant:
- Real-time update properties (1.2, 2.2, 5.4, 6.1) can be combined into one comprehensive property
- Email validation properties (1.4, 2.4, 10.2) test the same validation logic
- Empty field validation properties (1.3, 2.3, 3.4, 3.5, 7.3, 10.1) can be unified
- Tax calculation properties (4.3, 5.2) are identical
- Desktop layout properties (6.5, 9.2) are duplicates

The following properties represent the unique, non-redundant correctness guarantees:

### Property 1: Form data appears in preview
*For any* valid input entered in form fields (freelancer details, client details, or invoice metadata), the invoice preview should display that exact data in the corresponding section.
**Validates: Requirements 1.1, 2.1, 3.1, 3.2, 3.3**

### Property 2: Real-time preview updates
*For any* form field change, the invoice preview should update immediately without requiring a button click or page refresh.
**Validates: Requirements 1.2, 2.2, 5.4, 6.1**

### Property 3: Required field validation
*For any* attempt to print when required fields (freelancer name, client name, invoice number, issue date, due date) are empty or contain only whitespace, the system should prevent printing and display validation messages.
**Validates: Requirements 1.3, 2.3, 3.4, 3.5, 7.3, 10.1**

### Property 4: Email format validation
*For any* email input (freelancer or client), if the format is invalid (missing @, invalid domain structure), the system should display a validation warning.
**Validates: Requirements 1.4, 2.4, 10.2**

### Property 5: Line total calculation
*For any* line item with quantity Q and rate R, the line total should equal Q × R.
**Validates: Requirements 4.2**

### Property 6: Line tax calculation
*For any* line item with line total L and tax percentage T, the tax amount should equal L × (T / 100).
**Validates: Requirements 4.3, 5.2**

### Property 7: Subtotal calculation
*For any* set of line items, the subtotal should equal the sum of all line totals (Σ(quantity × rate) for all items).
**Validates: Requirements 5.1**

### Property 8: Grand total calculation
*For any* set of line items, the grand total should equal the sum of all line totals plus all line taxes (Σ(line total + line tax) for all items).
**Validates: Requirements 5.3**

### Property 9: Monetary formatting
*For any* calculated monetary value (line total, tax, subtotal, grand total), the displayed value should be formatted to exactly two decimal places.
**Validates: Requirements 5.5**

### Property 10: Add line item creates row
*For any* state of the line items table, clicking "Add Line Item" should increase the number of rows by one and the new row should contain empty fields for description, quantity, rate, and tax percentage.
**Validates: Requirements 4.1**

### Property 11: Remove line item deletes row and recalculates
*For any* line item row (except the last remaining row), clicking "Remove" should decrease the number of rows by one and all totals should be recalculated based on the remaining items.
**Validates: Requirements 4.4**

### Property 12: Print triggers browser dialog
*For any* valid invoice state, clicking "Print / Save as PDF" should invoke the browser's print functionality (window.print()).
**Validates: Requirements 7.1**

### Property 13: Reset clears all data
*For any* state of the form, clicking "Reset Invoice" (after confirmation) should clear all form fields, remove all line items except one empty row, clear the preview, and set all totals to 0.00.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4**

### Property 14: Reset requires confirmation
*For any* state of the form, clicking "Reset Invoice" should display a confirmation dialog before clearing data.
**Validates: Requirements 8.5**

### Property 15: Enter key doesn't submit form
*For any* line item input field, pressing the Enter key should not trigger form submission.
**Validates: Requirements 10.4**

## Error Handling

### Input Validation Errors

**Empty Required Fields**
- Error: User attempts to print without filling required fields
- Handling: Display inline error messages next to empty fields, prevent print dialog from opening, focus on first invalid field

**Invalid Email Format**
- Error: User enters malformed email address
- Handling: Display validation message near email field, use HTML5 email input validation, allow form to continue but warn user

**Invalid Numeric Input**
- Error: User attempts to enter non-numeric values in quantity, rate, or tax fields
- Handling: HTML5 number input prevents non-numeric entry, use step="0.01" for decimal support, default to 0 if empty

### Calculation Errors

**Division by Zero**
- Error: Not applicable (no division operations in calculations)
- Handling: N/A

**Floating Point Precision**
- Error: JavaScript floating point arithmetic may produce imprecise results (e.g., 0.1 + 0.2 = 0.30000000000000004)
- Handling: Always round monetary calculations to 2 decimal places using toFixed(2), display formatted values

**Negative Values**
- Error: User enters negative quantities or rates
- Handling: Use min="0" attribute on number inputs to prevent negative values

### UI Errors

**Missing DOM Elements**
- Error: JavaScript tries to access elements that don't exist
- Handling: Use defensive programming with null checks, ensure all IDs referenced in JavaScript exist in HTML

**Event Listener Failures**
- Error: Event listeners don't attach properly
- Handling: Place script tag at end of body to ensure DOM is loaded, use DOMContentLoaded if needed

### Print Errors

**Print Dialog Cancelled**
- Error: User cancels print dialog
- Handling: No action needed, form remains in normal state

**Browser Doesn't Support Print**
- Error: window.print() not available (rare)
- Handling: Check for window.print existence before calling, show fallback message

## Testing Strategy

### Unit Testing Approach

The application will use Jest for unit testing with JSDOM to simulate browser environment. Tests will focus on:

**Calculation Functions**
- Test line total calculation with various quantity/rate combinations
- Test tax calculation with various percentages including 0% and 100%
- Test subtotal calculation with multiple line items
- Test grand total calculation with mixed taxed and non-taxed items
- Test monetary formatting with edge cases (0, 0.1, 0.999, large numbers)

**Validation Functions**
- Test required field validation with empty strings, whitespace, and null values
- Test email validation with valid and invalid formats
- Test numeric input validation

**DOM Manipulation Functions**
- Test adding line items increases row count
- Test removing line items decreases row count and updates totals
- Test reset function clears all fields and resets state
- Test preview update function reflects form data

**Example Unit Tests:**
```javascript
describe('Line Total Calculation', () => {
  test('calculates line total correctly', () => {
    expect(calculateLineTotal(5, 10)).toBe(50);
    expect(calculateLineTotal(2.5, 15.75)).toBe(39.38);
  });
});

describe('Tax Calculation', () => {
  test('calculates tax amount correctly', () => {
    expect(calculateTax(100, 10)).toBe(10);
    expect(calculateTax(50, 0)).toBe(0);
  });
});
```

### Property-Based Testing Approach

The application will use fast-check (JavaScript property-based testing library) to verify universal properties hold across many randomly generated inputs.

**Configuration:**
- Each property test will run a minimum of 100 iterations
- Tests will use fast-check's built-in generators for numbers, strings, and arrays
- Custom generators will be created for valid invoice data structures

**Property Test Implementation:**

Each property-based test will be tagged with a comment referencing the design document:
```javascript
// Feature: freelance-invoice-generator, Property 5: Line total calculation
```

**Property Tests to Implement:**

1. **Line Total Calculation Property** (Property 5)
   - Generate random quantities and rates
   - Verify line total = quantity × rate for all inputs
   - Test with decimals, whole numbers, zero values

2. **Tax Calculation Property** (Property 6)
   - Generate random line totals and tax percentages (0-100)
   - Verify tax = line total × (tax% / 100) for all inputs

3. **Subtotal Calculation Property** (Property 7)
   - Generate random arrays of line items (1-20 items)
   - Verify subtotal = sum of all line totals

4. **Grand Total Calculation Property** (Property 8)
   - Generate random arrays of line items with varying tax percentages
   - Verify grand total = sum of (line total + line tax) for all items

5. **Monetary Formatting Property** (Property 9)
   - Generate random monetary values (including edge cases)
   - Verify all formatted values have exactly 2 decimal places
   - Verify formatting doesn't change the rounded value

6. **Required Field Validation Property** (Property 3)
   - Generate random combinations of empty/filled required fields
   - Verify validation fails when any required field is empty
   - Verify validation passes when all required fields are filled

7. **Real-time Update Property** (Property 2)
   - Generate random form data changes
   - Verify preview DOM updates after each change
   - Verify preview content matches form input

**Example Property Test:**
```javascript
// Feature: freelance-invoice-generator, Property 5: Line total calculation
test('line total equals quantity times rate for all inputs', () => {
  fc.assert(
    fc.property(
      fc.float({ min: 0, max: 10000 }), // quantity
      fc.float({ min: 0, max: 10000 }), // rate
      (quantity, rate) => {
        const lineTotal = calculateLineTotal(quantity, rate);
        const expected = parseFloat((quantity * rate).toFixed(2));
        return Math.abs(lineTotal - expected) < 0.01;
      }
    ),
    { numRuns: 100 }
  );
});
```

### Integration Testing

**End-to-End User Flows**
- Test complete invoice creation flow from empty form to print
- Test adding multiple line items and verifying calculations
- Test reset functionality with populated form
- Test responsive layout at different viewport sizes

### Manual Testing Checklist

- [ ] Test in Chrome, Firefox, Safari, Edge
- [ ] Test on mobile devices (iOS, Android)
- [ ] Test print output on different paper sizes
- [ ] Test with screen readers for accessibility
- [ ] Test keyboard navigation (Tab, Enter, Escape)
- [ ] Verify visual design matches specifications

## Implementation Notes

### Technology Choices

**No Framework Decision**
- Vanilla JavaScript chosen for zero dependencies and minimal file size
- Direct DOM manipulation for maximum performance
- No build step required - single HTML file can be opened directly

**CSS Approach**
- CSS Grid for main layout (form/preview split)
- Flexbox for component-level layouts
- CSS custom properties for theming (colors, spacing)
- Media queries for responsive breakpoints (768px for mobile/desktop)

**Print Styling**
- Use @media print to hide form and show only preview
- Ensure proper page breaks and margins
- Test with browser print preview

### Performance Considerations

**Real-time Calculations**
- Calculations are simple arithmetic, no performance concerns
- No debouncing needed for input events
- Direct DOM updates are fast for this scale

**DOM Manipulation**
- Minimize reflows by batching updates where possible
- Use event delegation for line item buttons
- Cache frequently accessed DOM elements

### Accessibility Considerations

**Keyboard Navigation**
- All form fields accessible via Tab key
- Buttons accessible via Enter/Space
- Logical tab order (top to bottom, left to right)

**Screen Readers**
- Use semantic HTML (form, label, button, table)
- Associate labels with inputs using for/id
- Use aria-label for icon buttons
- Announce calculation updates with aria-live regions

**Visual Accessibility**
- Sufficient color contrast (WCAG AA minimum)
- Focus indicators on all interactive elements
- Text remains readable when zoomed to 200%
- No information conveyed by color alone

### Browser Compatibility

**Target Browsers**
- Chrome/Edge (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Mobile browsers (iOS Safari, Chrome Android)

**Required Features**
- CSS Grid (supported in all modern browsers)
- ES6 JavaScript (arrow functions, const/let, template literals)
- HTML5 input types (email, date, number)
- window.print() API

**Fallbacks**
- No fallbacks needed for modern browsers
- Graceful degradation for older browsers (basic layout still functional)

## Future Enhancements

Potential features for future versions (not in current scope):

1. **Local Storage Persistence**
   - Save invoice drafts automatically
   - Restore last invoice on page load
   - Save freelancer details for reuse

2. **Multiple Currency Support**
   - Currency selector
   - Currency symbols in display
   - Exchange rate calculations

3. **Invoice Templates**
   - Multiple visual themes
   - Custom logo upload
   - Color scheme customization

4. **Export Options**
   - Export to JSON
   - Import from JSON
   - Email invoice directly

5. **Calculation Enhancements**
   - Discount fields
   - Multiple tax rates
   - Automatic tax calculation based on location

6. **Invoice History**
   - List of past invoices
   - Search and filter
   - Duplicate invoice feature
