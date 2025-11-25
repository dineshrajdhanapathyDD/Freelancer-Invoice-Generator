# Freelance Invoice Generator

A single-page web application designed to help freelancers create clean, professional invoices quickly without complex tools like Excel or accounting software. The application provides a simple interface where users can input client details and line items, then instantly generate a neat invoice they can download or print.

## 🚀 Features

- **Single-File Application**: Entirely self-contained in one HTML file with embedded CSS and JavaScript
- **Real-Time Preview**: Live invoice preview updates as you type
- **Professional Design**: Clean, modern interface with soft blue and gray color theme
- **Automatic Calculations**: Instant calculation of line totals, subtotals, taxes, and grand totals
- **Multiple Line Items**: Add up to 20+ line items with descriptions, quantities, rates, and tax percentages
- **Print/PDF Export**: Browser-based print functionality for saving as PDF
- **Form Validation**: Required field validation with clear error messages
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **No Dependencies**: Pure vanilla JavaScript with no external libraries required
- **Privacy-Focused**: All processing happens in the browser - no data sent to servers

## 📋 Usage

### Quick Start

1. **Open the Application**
   - Simply open `index.html` in any modern web browser
   - No installation or build process required

2. **Fill in Your Details**
   - Enter your business name, email, phone, and address
   - These appear as the "From" section on the invoice

3. **Add Client Information**
   - Enter client name, email, and address
   - These appear as the "To" section on the invoice

4. **Set Invoice Metadata**
   - Invoice number (e.g., INV-001)
   - Issue date
   - Due date

5. **Add Line Items**
   - Click "+ Add Line Item" to add services or products
   - Enter description, quantity, rate, and optional tax percentage
   - Line totals calculate automatically
   - Click "Remove" to delete unwanted items

6. **Review Preview**
   - The right side shows a live preview of your invoice
   - All changes update instantly

7. **Print or Save**
   - Click "Print / Save as PDF"
   - Use your browser's print dialog to save as PDF
   - The form will be hidden, showing only the invoice

8. **Reset for New Invoice**
   - Click "Reset Invoice" to clear all fields
   - Confirmation dialog prevents accidental data loss

## 🎨 Design Features

### Color Theme
- **Primary Blue**: #4A90E2 - Headers, highlights, and accents
- **Light Blue**: #E8F4FF - Section backgrounds and subtle highlights
- **Dark Gray**: #333333 - Primary text color
- **Medium Gray**: #666666 - Secondary text and labels
- **Light Gray**: #F5F5F5 - Page background

### Layout
- **Desktop**: Two-column layout with form on left, preview on right
- **Mobile**: Stacked layout with form above preview
- **Print**: Form hidden, only invoice preview shown

### Typography
- System font stack for optimal performance and native feel
- Clear hierarchy with distinct heading sizes
- Readable line height (1.6) for body text

## 🔧 Technical Details

### Architecture
- **Single HTML File**: All code contained in one file for portability
- **Embedded CSS**: Styles in `<style>` tag within `<head>`
- **Embedded JavaScript**: Logic in `<script>` tag at end of `<body>`
- **No Build Process**: Open directly in browser, no compilation needed

### Browser Compatibility
- **Chrome/Edge**: Latest 2 versions (full support)
- **Firefox**: Latest 2 versions (full support)
- **Safari**: Latest 2 versions (full support)
- **Mobile Browsers**: iOS Safari, Chrome Android (full support)

### Required Browser Features
- CSS Grid and Flexbox
- ES6 JavaScript (arrow functions, const/let, template literals)
- HTML5 input types (email, date, number, tel)
- window.print() API

### Calculations

**Line Total**
```
lineTotal = quantity × rate
```

**Line Tax**
```
lineTax = lineTotal × (taxPercent / 100)
```

**Line Grand Total**
```
lineGrandTotal = lineTotal + lineTax
```

**Invoice Subtotal**
```
subtotal = Σ(lineTotal for all items)
```

**Invoice Total Tax**
```
totalTax = Σ(lineTax for all items)
```

**Invoice Grand Total**
```
grandTotal = subtotal + totalTax
```

All monetary values are formatted to exactly 2 decimal places.

## ♿ Accessibility Features

- **Keyboard Navigation**: Full keyboard support with Tab, Enter, and Escape keys
- **Screen Reader Support**: Proper ARIA labels and semantic HTML
- **Focus Indicators**: Clear visual focus states for all interactive elements
- **Required Field Markers**: Visual asterisks (*) indicate required fields
- **Error Messages**: Clear, accessible validation messages
- **Live Regions**: ARIA live regions announce calculation updates

## 📱 Responsive Breakpoints

- **Desktop**: 769px and above (two-column layout)
- **Mobile**: 768px and below (stacked layout)

## 🔒 Privacy & Security

- **No Server Communication**: All processing happens in the browser
- **No Data Storage**: No cookies, localStorage, or external storage
- **No Tracking**: No analytics or third-party scripts
- **Client-Side Only**: Your invoice data never leaves your device

## 📄 File Structure

```
index.html
├── <head>
│   ├── Meta tags
│   └── <style> (Embedded CSS)
└── <body>
    ├── Form Section
    │   ├── Your Details
    │   ├── Client Details
    │   ├── Invoice Details
    │   ├── Line Items Table
    │   └── Action Buttons
    ├── Preview Section
    │   ├── Invoice Header
    │   ├── Parties Information
    │   ├── Invoice Dates
    │   ├── Line Items Table
    │   └── Totals Summary
    └── <script> (Embedded JavaScript)
```

## 🚀 Deployment Options

### Option 1: Local Use
- Download `index.html`
- Open directly in browser
- Bookmark for quick access

### Option 2: Web Hosting
- Upload `index.html` to any web server
- Access via URL
- Share with team members

### Option 3: GitHub Pages
- Add to GitHub repository
- Enable GitHub Pages
- Access at `https://[username].github.io/[repo]/index.html`

## 🛠️ Customization

### Changing Colors
Edit the CSS custom properties in the `:root` selector:

```css
:root {
    --primary-blue: #4A90E2;
    --light-blue: #E8F4FF;
    --dark-gray: #333333;
    /* ... other colors ... */
}
```

### Modifying Layout
- Adjust grid columns in `.container` for different split ratios
- Change breakpoint in `@media (max-width: 768px)` for responsive behavior
- Modify spacing variables (`--spacing-xs`, `--spacing-sm`, etc.)

### Adding Features
The modular JavaScript structure makes it easy to add:
- Currency selection
- Discount fields
- Multiple tax rates
- Logo upload
- Invoice templates
- Local storage persistence

## 📝 Future Enhancements

Potential features for future versions (not currently implemented):

1. **Local Storage Persistence**
   - Save invoice drafts automatically
   - Restore last invoice on page load
   - Save freelancer details for reuse

2. **Multiple Currency Support**
   - Currency selector dropdown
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
   - Discount fields (percentage or fixed amount)
   - Multiple tax rates per line item
   - Automatic tax calculation based on location

6. **Invoice History**
   - List of past invoices
   - Search and filter functionality
   - Duplicate invoice feature

## 🐛 Known Limitations

- No server-side storage (by design for privacy)
- No automatic invoice numbering
- No email sending capability
- Print styling depends on browser print implementation
- No multi-currency support
- No discount calculations

## 📞 Support

For issues or questions:
- Check browser console for JavaScript errors
- Ensure you're using a modern browser (Chrome, Firefox, Safari, Edge)
- Verify JavaScript is enabled in browser settings
- Try clearing browser cache and reloading

## 📄 License

This project is open source and available under the MIT License.

---

**Version**: 1.0.0  
**Last Updated**: November 2025  
**Status**: Production Ready
