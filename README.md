# LeaseFlow

A full-stack MERN-based Property Rental Management System that simplifies the rental process by connecting property owners and tenants on a secure digital platform.

LeaseFlow streamlines the complete rental lifecycle—from property discovery to successful rental approval—through role-based access, verified property listings, automated rental request management, and secure communication.

---

## Project Overview

LeaseFlow modernizes the traditional property rental process by providing a transparent, secure, and efficient platform for tenants, property owners, and administrators.

The platform eliminates broker dependency by allowing property owners to list verified rental properties while enabling tenants to search, filter, and request rentals directly through the application.

To improve fairness and security, rental requests automatically expire if owners do not respond within the configured time limit. Accepted properties are automatically locked to prevent duplicate bookings, and owner contact details are shared only after successful approval.

---

## Key Features

### Authentication & Security

- JWT Authentication
- Email OTP Verification
- Password Encryption using bcrypt
- Role-Based Access Control
- Protected Routes

### Tenant Module

- Search properties
- Filter properties by location, rent and property type
- Google Maps integration
- Save favourite properties
- Submit rental requests
- Track request status
- View current rentals
- Receive owner contact details after approval

### Owner Module

- Add and manage properties
- Upload property images
- Upload tax verification documents
- View tenant requests
- Accept or reject rental requests
- Automatic property locking after approval
- Verification status tracking

### Admin Module

- Verify property tax documents
- Approve or reject properties
- Monitor users and listings
- Manage platform authenticity

### Smart Rental Workflow

- Automatic rental request expiry using Node-cron
- Duplicate booking prevention
- Secure contact sharing
- Verified property listings

---

## Tech Stack

### Frontend

- React.js
- Bootstrap
- CSS

### Backend

- Node.js
- Express.js

### Database

- MongoDB Atlas

### Authentication & Security

- JWT
- bcrypt.js
- Email OTP Verification using Nodemailer

### Cloud Services

- Cloudinary
- Multer
- Multer Storage Cloudinary

### APIs

- Google Maps API

### Task Scheduling

- Node-cron

### Development Tools

- Git
- GitHub
- Postman
- VS Code

---

## Project Structure

```
LeaseFlow/
│
├── frontend/
├── backend/
├── database/
├── .postman/
├── README.md
└── package.json
```

---

## Key Contributions

As part of this collaborative team project, my primary contributions include:

- Contributed to the development of tenant-side functionalities, including property search, rental request workflow, and My Rentals.
- Implemented Email OTP verification with OTP expiry, resend functionality, and duplicate email/phone validation for secure user registration.
- Enhanced the Tenant and Owner interfaces by improving layouts, usability, and overall user experience.
- Implemented Property ID display and image watermarking to improve property authenticity and reduce misuse of property listings.
- Contributed to backend development by implementing and testing Rental Request Management APIs.
- Collaborated on backend integration, API testing, bug fixes, and feature refinement using Git, GitHub, MongoDB Atlas, and Postman.

---

## Team Members

| Team Member | Role & Contributions |
|------------|----------------------|
| **V.L.S. Jyothi** | Tenant Module, Rental Request Workflow, Email OTP Verification, UI Design & Development, Feature Integration, Git Collaboration |
| V.B.L. Tulasi | Project Architecture, MongoDB Integration, Cloudinary Integration, Property Management & Property Details |
| V. Pujitha | Owner Module, Property Management, Tenant Request Handling, Automatic Request Expiry (Node-cron) |
| S.V.S. Spoorthi | Admin Module and Property Verification System |

---

## Future Enhancements

- Online rent payment integration
- Real-time chat between owners and tenants
- Push notifications
- Mobile application
- AI-powered property recommendations

---

## License

This repository is maintained for educational purposes.

LeaseFlow was developed as a collaborative academic team project.
