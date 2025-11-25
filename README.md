# Freelance Invoice Generator

A simple, elegant, single-page web application for creating professional invoices without the complexity of Excel or accounting software. Perfect for freelancers who need to generate clean invoices quickly.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)


## 🔗 Live Demo:
👉 https://dineshrajdhanapathydd.github.io/Freelancer-Invoice-Generator/

## ✨ Features

- **Single-File Application** - Everything in one HTML file, no dependencies
- **Real-Time Preview** - See your invoice update as you type
- **Automatic Calculations** - Subtotals, taxes, and grand totals calculated instantly
- **Dynamic Line Items** - Add or remove as many line items as needed
- **Print/PDF Export** - One-click printing or save as PDF
- **Responsive Design** - Works perfectly on desktop, tablet, and mobile
- **Professional Styling** - Clean, modern design with soft blue and gray theme
- **Form Validation** - Ensures all required fields are filled before printing
- **Accessibility** - ARIA labels, keyboard navigation, and screen reader support

## 🚀 Quick Start

### Option 1: Direct Use
1. Download `index.html`
2. Open it in any modern web browser
3. Start creating invoices!

### Option 2: Local Server
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Then open http://localhost:8000
```

## 📋 How to Use

### 1. Fill in Your Details
- Enter your name, email, phone, and business address
- These appear in the "From" section of the invoice

### 2. Add Client Information
- Enter client name, email, and address
- These appear in the "To" section of the invoice

### 3. Set Invoice Metadata
- Invoice number (e.g., INV-001)
- Issue date
- Due date

### 4. Add Line Items
- Click "+ Add Line Item" to add services/products
- Enter description, quantity, rate, and optional tax percentage
- Line totals calculate automatically
- Click "Remove" to delete unwanted items

### 5. Review & Print
- Check the live preview on the right
- Click "Print / Save as PDF" to generate the final invoice
- Use your browser's print dialog to save as PDF

### 6. Reset (Optional)
- Click "Reset Invoice" to clear all data and start fresh
- Confirmation required to prevent accidental data loss

## 💡 Key Calculations

The application automatically calculates:

```
Line Total = Quantity × Rate
Line Tax = Line Total × (Tax% ÷ 100)
Subtotal = Σ(All Line Totals)
Total Tax = Σ(All Line Taxes)
Grand Total = Subtotal + Total Tax
```

All monetary values are formatted to 2 decimal places.

## 🎨 Design Features

### Color Theme
- **Primary Blue**: #4A90E2
- **Light Blue**: #E8F4FF
- **Dark Gray**: #333333
- **Medium Gray**: #666666
- **Light Gray**: #F5F5F5

### Layout
- **Desktop**: Two-column layout (form left, preview right)
- **Mobile**: Stacked layout (form above, preview below)
- **Print**: Form hidden, only invoice preview shown

## ⌨️ Keyboard Shortcuts

- **Tab**: Navigate between fields
- **Enter**: Prevented in line items (won't accidentally submit)
- **Ctrl/Cmd + P**: Print invoice (after clicking Print button)

## 🔒 Data Privacy

- **No Server**: All data stays in your browser
- **No Tracking**: No analytics or external requests
- **No Storage**: Data is not saved (refresh clears everything)

## 🌐 Browser Compatibility

Tested and working on:
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Android)

Requires modern browser with support for:
- CSS Grid
- ES6 JavaScript
- HTML5 input types

## 📱 Responsive Breakpoints

- **Desktop**: > 768px (two-column layout)
- **Mobile**: ≤ 768px (stacked layout)

## ♿ Accessibility

- Semantic HTML5 structure
- ARIA labels on all interactive elements
- ARIA live regions for dynamic content updates
- Keyboard navigation support
- Focus indicators on all interactive elements
- Screen reader compatible

## 🛠️ Technical Details

### Architecture
- **Single HTML file** with embedded CSS and JavaScript
- **No dependencies** - pure vanilla JavaScript
- **No build process** - ready to use immediately

### File Size
- Approximately 25KB uncompressed
- Loads instantly on any connection

### Technologies
- HTML5
- CSS3 (Grid, Flexbox, Custom Properties)
- Vanilla JavaScript (ES6+)

## 📄 File Structure

```
freelance-invoice-generator/
├── index.html              # Complete application (single file)
├── README.md              # This file
└── .kiro/
    └── specs/
        └── freelance-invoice-generator/
            ├── requirements.md    # Feature requirements
            ├── design.md         # Technical design
            └── tasks.md          # Implementation tasks
```

## 🤝 Contributing

This is a single-purpose tool designed to be simple and self-contained. If you'd like to suggest improvements:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📝 License

MIT License - feel free to use, modify, and distribute as needed.

## 🎯 Use Cases

Perfect for:
- Freelance developers, designers, consultants
- Small business owners
- Independent contractors
- Anyone needing quick, professional invoices

## 🚫 Limitations

- No data persistence (refresh clears data)
- No cloud storage or sync
- No invoice history
- No email integration
- Single currency (USD with $ symbol)

## 💡 Tips

1. **Save Your Work**: Print to PDF immediately to save your invoice
2. **Reuse Details**: Keep a text file with your business details to copy/paste
3. **Naming Convention**: Use consistent invoice numbering (e.g., INV-2024-001)
4. **Tax Rates**: Enter tax as percentage (e.g., 10 for 10%)
5. **Browser Print**: Use "Save as PDF" in print dialog for digital copies

## 🔮 Future Enhancements

Potential features for future versions:
- Local storage for draft invoices
- Multiple currency support
- Custom logo upload
- Invoice templates
- Export to JSON
- Email integration

## 📞 Support

For issues or questions:
- Check the browser console for errors
- Ensure you're using a modern browser
- Try clearing browser cache
- Test in a different browser

## 🙏 Acknowledgments

Built with modern web standards and best practices for accessibility, performance, and user experience.

---

**Made with ❤️ for freelancers who value simplicity**

## 📄 License

This project is open source and available under the MIT License.

