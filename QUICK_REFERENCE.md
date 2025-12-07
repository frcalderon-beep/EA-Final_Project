# EventPro UI Prototype - Quick Reference Guide

## 📋 Quick Navigation

### Main Pages
| Page | File | Purpose |
|------|------|---------|
| **Home** | `index.html` | Welcome & module navigation |
| **Client Portal** | `client-portal.html` | Event booking & management |
| **Admin Panel** | `admin-dashboard.html` | Event approval & calendar |
| **Vendor Mgmt** | `vendor-registration.html` | Vendor coordination |
| **Guest Mgmt** | `guest-management.html` | RSVP, check-in, feedback |

## 🎨 Color Quick Reference

### Status Colors
- 🟡 **Pending**: `#ffc107` - Awaiting action
- 🔵 **Confirmed**: `#17a2b8` - Approved/Confirmed
- 🟢 **Paid/Approved**: `#28a745` - Complete
- 🔴 **Rejected/Declined**: `#f44336` - Negative status
- 🟦 **Processing**: `#2196f3` - In progress

### Guest Categories
- 👑 **VIP**: `#ff9800` - Orange badge
- 👤 **Regular**: `#2196f3` - Blue badge
- 📰 **Media**: `#ffc107` - Yellow badge

### Main Brand
- 🟣 **Primary**: `#667eea` (Purple)
- 🟣 **Dark**: `#764ba2` (Dark Purple)

## 🔘 Button Classes

```html
<!-- Primary (Gradient Purple) -->
<button class="btn btn-primary">Primary Action</button>

<!-- Secondary (Gray) -->
<button class="btn btn-secondary">Secondary Action</button>

<!-- Success (Green) -->
<button class="btn btn-success">Approve / Confirm</button>

<!-- Danger (Red) -->
<button class="btn btn-danger">Delete / Reject</button>

<!-- Warning (Orange) -->
<button class="btn btn-warning">Edit / Review</button>

<!-- Info (Blue) -->
<button class="btn btn-info">View / Details</button>

<!-- Sizes -->
<button class="btn btn-primary btn-sm">Small Button</button>
<button class="btn btn-primary btn-block">Full Width</button>
```

## 🏷️ Badge Classes

```html
<!-- Status Badges -->
<span class="badge badge-pending">Pending</span>
<span class="badge badge-confirmed">Confirmed</span>
<span class="badge badge-paid">Paid</span>
<span class="badge badge-approved">Approved</span>
<span class="badge badge-rejected">Rejected</span>
<span class="badge badge-processing">Processing</span>

<!-- Check-in Badges -->
<span class="badge badge-checkedin">Checked In</span>
<span class="badge badge-notarrived">Not Arrived</span>

<!-- Category Badges -->
<span class="badge badge-vip">VIP</span>
<span class="badge badge-regular">Regular</span>
<span class="badge badge-media">Media</span>
```

## 📐 Layout Classes

### Grid Systems
```html
<!-- 2-column grid (min 400px per col) -->
<div class="grid grid-2">
  <div class="card">...</div>
  <div class="card">...</div>
</div>

<!-- 3-column grid (min 300px per col) -->
<div class="grid grid-3">
  <div class="card">...</div>
  <div class="card">...</div>
  <div class="card">...</div>
</div>

<!-- 4-column grid (min 250px per col) -->
<div class="grid grid-4">
  <div class="card">...</div>
  <div class="card">...</div>
  <div class="card">...</div>
  <div class="card">...</div>
</div>
```

### Flex Layouts
```html
<!-- Center both axes -->
<div class="flex-center">...</div>

<!-- Space between -->
<div class="flex-between">...</div>

<!-- Column direction -->
<div class="flex-column">...</div>
```

## 🎯 Common Components

### Form Structure
```html
<form>
  <div class="form-section">
    <h3 class="form-section-title">Section Title</h3>
    
    <div class="form-row">
      <div class="form-group">
        <label for="field-id">Label Text *</label>
        <input type="text" id="field-id" name="field" required>
      </div>
      <div class="form-group">
        <label for="select-id">Select *</label>
        <select id="select-id" required>
          <option value="">Choose...</option>
          <option value="1">Option 1</option>
        </select>
      </div>
    </div>
  </div>
  
  <div class="btn-group right">
    <button type="reset" class="btn btn-secondary">Clear</button>
    <button type="submit" class="btn btn-primary">Submit</button>
  </div>
</form>
```

### Table Structure
```html
<div class="table-container">
  <table>
    <thead>
      <tr>
        <th>Column 1</th>
        <th>Column 2</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Data 1</td>
        <td>Data 2</td>
        <td>
          <button class="btn btn-info btn-sm">View</button>
          <button class="btn btn-success btn-sm">Approve</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

### Card Structure
```html
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <!-- Card content -->
  </div>
  <div class="card-footer">
    <!-- Footer content -->
  </div>
</div>
```

### Search & Filter
```html
<div class="search-filter-section">
  <div class="search-bar">
    <input type="text" placeholder="Search...">
    <button class="btn btn-info btn-sm">🔍 Search</button>
  </div>
  <div class="filter-group">
    <select>
      <option value="">All Status</option>
      <option value="pending">Pending</option>
      <option value="approved">Approved</option>
    </select>
    <select>
      <option value="">All Categories</option>
      <option value="vip">VIP</option>
      <option value="regular">Regular</option>
    </select>
  </div>
</div>
```

### Modal Structure
```html
<div class="modal" id="approval-modal">
  <div class="modal-content">
    <div class="modal-header">
      <h2>Modal Title</h2>
      <button class="modal-close" onclick="closeModal()">&times;</button>
    </div>
    <div class="modal-body">
      <!-- Form or content -->
    </div>
    <div class="modal-footer">
      <button class="btn btn-secondary" onclick="closeModal()">Cancel</button>
      <button class="btn btn-primary">Confirm</button>
    </div>
  </div>
</div>
```

## 📱 Responsive Breakpoints

### Desktop (1200px+)
- Full navigation visible
- Multi-column layouts
- Complete feature set
- Large fonts and spacing

### Tablet (768px - 1199px)
- Optimized navigation
- 2-column grid layouts
- Reduced font sizes
- Adjusted spacing

### Mobile (Below 768px)
- Stacked navigation
- Single column layouts
- Touch-friendly buttons
- Minimal spacing

## 🎨 Typography Classes

```html
<!-- Headings -->
<h1 class="page-title">Page Title</h1>
<h2>Section Title</h2>
<h3 class="form-section-title">Form Section</h3>

<!-- Utility Classes -->
<p class="text-muted">Muted text</p>
<p class="text-center">Center aligned</p>
<p class="text-right">Right aligned</p>
<span class="text-success">Success text</span>
<span class="text-danger">Danger text</span>
<span class="text-warning">Warning text</span>
<span class="text-info">Info text</span>
```

## 📏 Spacing Utilities

### Margin Classes
```html
<!-- Top margin -->
<div class="mt-1">0.5rem</div>
<div class="mt-2">1rem</div>
<div class="mt-3">1.5rem</div>
<div class="mt-4">2rem</div>

<!-- Bottom margin -->
<div class="mb-1">0.5rem</div>
<div class="mb-2">1rem</div>
<div class="mb-3">1.5rem</div>
<div class="mb-4">2rem</div>
```

### Padding Classes
```html
<!-- Padding -->
<div class="p-1">0.5rem</div>
<div class="p-2">1rem</div>
<div class="p-3">1.5rem</div>
<div class="p-4">2rem</div>
```

## 🔤 Header & Navigation

```html
<header>
  <div class="header-container">
    <div class="logo">📅 EventPro</div>
    <nav>
      <ul>
        <li><a href="client-portal.html">Dashboard</a></li>
        <li><a href="admin-dashboard.html">Admin</a></li>
        <li><a href="vendor-registration.html">Vendors</a></li>
        <li><a href="guest-management.html">Guests</a></li>
      </ul>
    </nav>
    <div class="user-info">
      <span class="user-badge">👤 Account Type</span>
    </div>
  </div>
</header>
```

## 📅 Calendar Component

```html
<div class="calendar">
  <div class="calendar-header">
    <h3>Month Year</h3>
    <div class="calendar-nav">
      <button class="btn btn-secondary btn-sm">&lt; Previous</button>
      <button class="btn btn-secondary btn-sm">Today</button>
      <button class="btn btn-secondary btn-sm">Next &gt;</button>
    </div>
  </div>

  <div class="weekdays">
    <div class="weekday-header">Sunday</div>
    <!-- ... 7 days ... -->
  </div>

  <div class="calendar-days">
    <!-- Date cells with different classes: -->
    <div class="calendar-day">1</div>
    <div class="calendar-day today">22</div>
    <div class="calendar-day booked">15</div>
    <div class="calendar-day unavailable">6</div>
    <div class="calendar-day other-month">30</div>
  </div>
</div>
```

## 🔐 Form Validation

```html
<!-- HTML5 Validation Attributes -->
<input type="text" required> <!-- Required field -->
<input type="email" required> <!-- Email format -->
<input type="tel" required> <!-- Phone number -->
<input type="number" min="1" max="100"> <!-- Number range -->
<input type="date" required> <!-- Date picker -->
<input type="time" required> <!-- Time picker -->

<!-- Custom validation feedback with CSS -->
<input required>
<input:valid { border-color: green; }
<input:invalid { border-color: red; }
```

## 🎬 Common Interactions

### Open Modal
```javascript
document.getElementById('modal-id').classList.add('active');
```

### Close Modal
```javascript
document.getElementById('modal-id').classList.remove('active');
```

### Calculate Form Value
```javascript
const input1 = parseFloat(document.getElementById('field1').value) || 0;
const input2 = parseFloat(document.getElementById('field2').value) || 0;
const total = input1 + input2;
document.getElementById('total').value = total.toFixed(2);
```

### Filter Table
```javascript
const searchTerm = document.getElementById('search').value.toLowerCase();
document.querySelectorAll('tbody tr').forEach(row => {
  const text = row.textContent.toLowerCase();
  row.style.display = text.includes(searchTerm) ? '' : 'none';
});
```

## 📊 Dashboard Statistics Card

```html
<div class="card text-center">
  <div style="font-size: 2.5rem; color: #667eea; margin-bottom: 0.5rem;">
    24
  </div>
  <div style="font-weight: 600; color: #333;">
    Confirmed Events
  </div>
  <div style="color: #999; font-size: 0.9rem;">
    This month
  </div>
</div>
```

## 🎯 Best Practices

### Semantic HTML
- Use `<form>` for forms, not `<div>`
- Use `<table>` for tabular data
- Use `<section>` for content sections
- Use `<header>`, `<footer>`, `<nav>`
- Use `<label>` for form labels

### Accessibility
- Always use `<label>` with form inputs
- Use `required` attribute for mandatory fields
- Use semantic color + text for status
- Ensure keyboard navigation
- Test with screen readers

### Performance
- Minimize CSS
- Minimize HTML
- Optimize images
- No render-blocking resources
- Fast first-meaningful paint

### Maintainability
- Use consistent class names
- Organize CSS logically
- Comment complex sections
- Keep HTML structure clean
- Reuse component classes

## 🚀 Quick Start Checklist

- [ ] Extract all files to same directory
- [ ] Open `index.html` in browser
- [ ] Navigate to each module
- [ ] Test responsive design (resize browser)
- [ ] Check forms and interactions
- [ ] Review colors and branding
- [ ] Customize colors if needed
- [ ] Deploy to web server

## 📞 Support Resources

### File-by-File Help
- `README.md` - User guide
- `PROJECT_DOCUMENTATION.md` - Technical details
- `styles.css` - CSS code comments
- `*.html` - HTML code structure

### Testing Tools
- W3C HTML Validator: validator.w3.org
- W3C CSS Validator: jigsaw.w3.org/css-validator
- Lighthouse: Chrome DevTools
- WAVE Accessibility: wave.webaim.org

### Common Customizations
1. Change colors → Edit color codes in CSS
2. Change fonts → Update font-family in body
3. Change spacing → Adjust rem values
4. Add new badge → Copy badge style, change colors
5. Add new button variant → Create new .btn-* class

---

## 📋 Feature Checklist

### Client Portal ✅
- [ ] Event request form
- [ ] Status tracking
- [ ] Event statistics
- [ ] Filter & search

### Admin Dashboard ✅
- [ ] Statistics cards
- [ ] Availability calendar
- [ ] Pending requests
- [ ] Approval workflow
- [ ] Invoice management

### Vendor Management ✅
- [ ] Vendor registration
- [ ] Vendor directory
- [ ] Quotation tracking
- [ ] Purchase orders
- [ ] Compliance status

### Guest Management ✅
- [ ] Guest registration
- [ ] RSVP tracking
- [ ] Digital check-in
- [ ] Feedback collection
- [ ] Attendance metrics

### Design Features ✅
- [ ] Responsive design
- [ ] Color-coded badges
- [ ] Interactive forms
- [ ] Data tables
- [ ] Modal dialogs
- [ ] Calendar view
- [ ] Accessibility

---

**Version**: 1.0
**Last Updated**: November 25, 2025
**Status**: Complete and Production-Ready
