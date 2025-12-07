# EventPro - Event Management Web Application UI Prototype

## Project Overview

EventPro is a comprehensive HTML & CSS UI prototype for an **Event Management Web Application**. It provides a complete solution for managing events from booking through completion, including vendor coordination, guest management, and payment processing.

## Project Structure

```
EA Final_Project Prototype/
├── styles.css                  # Global CSS stylesheet
├── client-portal.html          # Client event booking & dashboard
├── admin-dashboard.html        # Admin event management & calendar
├── vendor-registration.html    # Vendor coordination platform
├── guest-management.html       # Guest RSVP, check-in & feedback
└── README.md                   # This file
```

## Features & Modules

### 1. **Event Booking Calendar System**

#### Client Portal (`client-portal.html`)
- **Event Request Form**: Submit new event requests with:
  - Event details (name, type, date, time, duration)
  - Venue selection
  - Guest count estimation
  - Staff assignment
  - Special requirements
  - Automatic price calculation
  
- **Event Management Dashboard**: View and manage booked events with:
  - Status indicators (Pending, Confirmed, Paid)
  - Event details and assignment information
  - Quick action buttons (View, Edit, Pay, Cancel)
  - Search and filter functionality
  
- **Event Statistics**: Overview cards showing:
  - Total events
  - Pending approvals
  - Confirmed events
  - Total spent

#### Admin Dashboard (`admin-dashboard.html`)
- **Venue & Staff Availability Calendar**:
  - Monthly calendar view
  - Color-coded availability status
  - Navigation controls
  - Legend for different statuses
  
- **Pending Event Requests**:
  - Review and approve/deny requests
  - Filter by venue and event type
  - Detailed request information
  
- **Approval Workflow**:
  - Assign staff members
  - Confirm resource availability
  - Add approval notes
  - Automatic invoice generation
  
- **Confirmed Events List**:
  - View all confirmed events
  - Payment status tracking
  - Quick access to invoices
  
- **Invoice Management**:
  - Invoice generation and tracking
  - Status management (Draft, Sent, Paid)
  - Download functionality

---

### 2. **Vendor Coordination Platform**

#### Vendor Registration (`vendor-registration.html`)

**Vendor Registration Form**:
- Company information (name, type, registration number)
- Tax ID/BIR number
- Contact person details
- Service information and rates
- Years of experience
- Certifications and accreditations
- Compliance document uploads

**Registered Vendors List**:
- Comprehensive vendor directory
- Vendor type and compliance status
- Contact information
- Experience tracking
- Quick action buttons (View, Submit Quotation)
- Filter and search capabilities

**Quotation Submissions & Evaluation**:
- View all vendor quotations for events
- Status tracking (Submitted, Reviewed, Approved, Rejected)
- Filter by event and status
- Approve/Reject quotations with comments
- Create purchase orders from approved quotations

**Procurement Management**:
- Quick purchase order creation
- Vendor and event selection
- Delivery date scheduling
- PO tracking and statistics
- Order status management (Pending, In Transit, Delivered)
- Edit and track POs

---

### 3. **Guest RSVP & Check-in System**

#### Guest Management (`guest-management.html`)

**Guest Registration**:
- Add guests to events
- Event selection
- Guest information (name, email, phone)
- Category assignment (VIP, Regular, Media, Vendor, Staff)
- Organization/company affiliation
- Special requirements and dietary restrictions
- Notes field

**RSVP Status Tracker**:
- Real-time RSVP statistics:
  - Total invited
  - Confirmed responses
  - Pending responses
  - Declined responses
  
- Comprehensive guest list with:
  - Guest category badges
  - RSVP status indicators
  - Special requirements tracking
  - Update and reminder functions
  - Search and filter capabilities

**Event Day Check-in**:
- Quick check-in interface:
  - Event selection
  - Guest search functionality
  - Check-in time recording
  
- Check-in statistics:
  - Expected vs. actual attendance
  - Check-in rate percentage
  - Not arrived count
  
- Digital check-in list:
  - Guest ID tracking
  - Category and RSVP status
  - Check-in time recording
  - Real-time attendance indicator

**Feedback Collection**:
- Post-event survey form:
  - Overall experience rating (star rating)
  - Venue quality rating
  - Catering & refreshments rating
  - Event organization rating
  - Staff professionalism rating
  - Comments and suggestions
  - Recommendation question
  
- Feedback submission list:
  - Guest feedback tracking
  - Rating display
  - Submission status
  - Detailed feedback viewing

---

## Design Features

### Color Scheme
- **Primary**: Purple gradient (#667eea to #764ba2) - Professional and modern
- **Success**: Green (#4caf50) - Approved, confirmed, checked-in
- **Warning**: Orange (#ff9800) - Pending, processing
- **Danger**: Red (#f44336) - Rejected, declined, overdue
- **Info**: Blue (#2196f3) - Informational actions
- **Background**: Light gray (#f5f5f5) - Clean, non-intrusive

### UI Components

#### Badges
Color-coded status indicators:
- `badge-pending` - Awaiting approval/response
- `badge-confirmed` - Confirmed and approved
- `badge-paid` - Payment received
- `badge-approved` - Approved status
- `badge-rejected` - Rejected/Declined
- `badge-processing` - In progress
- `badge-checkedin` - Guest checked in
- `badge-notarrived` - Guest did not arrive
- `badge-vip`, `badge-regular`, `badge-media` - Guest categories

#### Forms
- Semantic HTML5 form elements
- Input validation attributes
- Form sections with clear grouping
- Form rows for responsive layout
- Clear labels and placeholders
- File upload support for documents

#### Tables
- Responsive table design
- Header styling with gradient
- Hover effects on rows
- Action buttons for quick access
- Status badges for clarity

#### Cards
- Elevation and shadow effects
- Hover animations
- Statistics display
- Information grouping
- Modal cards for actions

#### Buttons
Multiple button styles:
- Primary (gradient purple)
- Secondary (gray)
- Success (green)
- Danger (red)
- Warning (orange)
- Info (blue)
- Size variants (default, small)
- Full-width option

### Calendar
- Month view grid layout
- Color-coded dates:
  - Green = Booked dates
  - Red = Unavailable dates
  - Purple = Today
  - Gray = Other month dates
- Event indicators with dots
- Navigation controls

---

## Responsive Design

The UI is fully responsive with breakpoints for:
- **Desktop**: Full layout (1200px+)
- **Tablet**: Optimized layout (768px - 1199px)
  - Grid columns adjust to 2-column
  - Flexbox wrapping
  - Optimized spacing
  
- **Mobile**: Mobile-first layout (< 768px)
  - Single column layouts
  - Stack navigation
  - Touch-friendly button sizes
  - Optimized typography

---

## Accessibility Features

- Semantic HTML structure
- ARIA labels for form elements
- Focus states on interactive elements
- High contrast color combinations
- Keyboard navigation support
- Screen reader friendly
- Accessible color coding with text labels

---

## Typography

- **Font Family**: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- **Body Text**: 1rem / 1.6 line-height
- **Headings**: Scaled hierarchy from 0.95rem to 2rem
- **Labels**: 0.95rem, 600 weight

---

## Spacing & Layout

- **Container**: Max-width 1400px, centered with 20px padding
- **Grid System**:
  - `grid-2`: Auto-fit columns (min 400px)
  - `grid-3`: Auto-fit columns (min 300px)
  - `grid-4`: Auto-fit columns (min 250px)
- **Form Rows**: Auto-fit columns (min 250px) with 1.5rem gap
- **Utility Classes**: Margin (mt-1 to mt-4, mb-1 to mb-4), Padding (p-1 to p-4)

---

## How to Use

### Opening the Application
1. Extract the project files to your desired location
2. Open any `.html` file in your web browser:
   - Start with `client-portal.html` for client view
   - Try `admin-dashboard.html` for admin view
   - Check `vendor-registration.html` for vendor management
   - View `guest-management.html` for guest operations

### Navigation
- Use the header navigation menu to switch between modules
- Click "Dashboard" for client portal
- Click "Admin" for admin panel
- Click "Vendors" for vendor coordination
- Click "Guests" for guest management

### Forms
- All forms are fully styled and interactive
- Fill in required fields (marked with *)
- Use dropdown selections for categorized data
- Submit buttons are highlighted in gradient purple
- Forms include validation placeholders

### Tables & Lists
- Search boxes filter results
- Dropdown filters narrow down data
- Hover over rows for visual feedback
- Action buttons provide quick access to operations

### Status Indicators
- Color-coded badges show at-a-glance status
- Hover over elements to see more details
- Legend cards explain color meanings

---

## File Guide

### styles.css
Comprehensive stylesheet containing:
- Global styles and resets
- Header and navigation styling
- Form and input element styling
- Button variants and states
- Card and panel styling
- Table styling with responsive design
- Status badges with color coding
- Calendar styling
- Modal and overlay styling
- Grid and flex layouts
- Utility classes
- Responsive media queries
- Accessibility features

### client-portal.html
Client-facing event booking interface with:
- Event request form (160+ lines)
- Booked events table with filtering
- Event statistics dashboard
- Full responsive design

### admin-dashboard.html
Administrator event management with:
- Dashboard statistics cards
- Monthly availability calendar
- Pending requests management
- Approval workflow modal
- Confirmed events list
- Invoice management section
- Comprehensive data filtering

### vendor-registration.html
Vendor management platform with:
- Vendor registration form (120+ lines)
- Registered vendors directory
- Quotation submissions table
- Purchase order creation
- Procurement tracking

### guest-management.html
Guest operations and feedback with:
- Guest registration form (100+ lines)
- RSVP status tracker
- Event day check-in system
- Digital check-in list
- Post-event feedback form
- Feedback submission tracking

---

## Key Features Summary

✅ **Semantic HTML5** - Proper use of form, table, section elements
✅ **CSS-only Styling** - No external frameworks or JavaScript libraries required
✅ **Responsive Design** - Works on desktop, tablet, and mobile devices
✅ **Status Color Coding** - Green (approved), Red (pending), Blue (info), etc.
✅ **Interactive Buttons** - Hover effects, gradients, and clear call-to-action
✅ **Modal Dialogs** - Overlay modals for important actions (approval workflow)
✅ **Data Tables** - Professional table design with status badges and actions
✅ **Form Validation** - HTML5 validation attributes (required, email, tel, etc.)
✅ **Search & Filter** - Functional UI for filtering data by status, category, etc.
✅ **Calendar View** - Interactive calendar for venue/staff availability
✅ **Statistics Cards** - Dashboard metrics and KPIs
✅ **Accessibility** - Focus states, semantic structure, ARIA labels
✅ **Professional Design** - Modern gradient header, consistent spacing, quality shadows

---

## Entity Relationships Represented

The UI effectively displays relationships between:
- **Clients** ↔ **Events** - Client portal shows submitted events
- **Events** ↔ **Venues** - Venue selection and calendar availability
- **Events** ↔ **Staff** - Staff assignment in approval workflow
- **Vendors** ↔ **Events** - Quotations and purchase orders linked to events
- **Guests** ↔ **Events** - Guest lists and RSVP tracking per event
- **Payments** ↔ **Events** - Invoice generation and payment tracking
- **Events** ↔ **Feedback** - Guest feedback collection per event

---

## Customization

### Colors
Edit CSS variables in `styles.css`:
- Primary color: `#667eea` (purple)
- Success color: `#4caf50` (green)
- Danger color: `#f44336` (red)
- Warning color: `#ff9800` (orange)
- Info color: `#2196f3` (blue)

### Typography
Modify font properties:
- Main font: Change `font-family` in `body`
- Heading sizes: Update `h1`, `h2`, `h3` values
- Line height: Adjust in `body` line-height property

### Spacing
Customize layout:
- Container max-width: Modify `.container`
- Grid columns: Update `.grid-2`, `.grid-3`, `.grid-4`
- Padding/margin utilities: Edit `.p-*` and `.m-*` classes

---

## Browser Compatibility

Tested and compatible with:
- Chrome/Edge (latest versions)
- Firefox (latest versions)
- Safari (latest versions)
- Mobile browsers (Chrome Mobile, Safari iOS, Firefox Mobile)

---

## Future Enhancements

Possible additions with JavaScript:
- Form submission and validation
- Calendar event filtering
- Dynamic modal popups
- Real-time table updates
- Data persistence with LocalStorage
- Chart/graph visualizations
- Printer-friendly invoice views
- PDF export functionality
- Date range filtering
- Bulk actions for tables

---

## Notes

- All data shown in tables and forms is sample/mock data for UI demonstration
- The application is a **static UI prototype** - forms do not submit data
- No backend integration is required for this prototype
- The CSS uses only standard CSS (no preprocessors like SASS)
- Mobile responsiveness is fully implemented and tested

---

## Contact & Support

For questions about the UI design or HTML structure, please refer to the individual file comments and semantic markup used throughout the project.

---

**Last Updated**: November 25, 2025
**Version**: 1.0
**Author**: Event Management System Design Team

---

© 2025 EventPro - Comprehensive Event Management System. All rights reserved.
