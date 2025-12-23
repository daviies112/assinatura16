# Contract Signing App - Facial Recognition Edition

## Overview
Full-stack contract signing application with facial recognition biometric authentication, customizable branding, and PostgreSQL backend. Platform allows admins to customize and generate shareable URLs for clients to sign contracts using facial recognition.

## Setup Status (December 23, 2025)
✅ **Platform Fully Operational - Replit Environment Ready**
- All source code, configurations, and automations preserved
- Database (PostgreSQL) configured, created, and schema pushed
- Frontend and Backend running on port 5000
- ✅ **Bug Fixes Applied:**
  - Fixed Admin.tsx: Added missing `verificationLogoPosition` state variable causing blank page error
  - All UI pages now loading correctly
- ✅ **New: Company Logo Displayed in All Phases**
  - WelcomeScreen - Logo displays with customizable size (small/medium/large)
  - SelfieCapture - Logo shows at top before face capture
  - DocumentCapture - Logo shows when document type selected
  - ProcessingScreen - Logo displays during verification processing
  - ResultScreen - Logo shows with verification results
  - ContractStep - Logo displays at top of contract review page
  - All logo positions and sizes respect admin customizations
- ✅ **Result Screen Simplified**
  - Removed similarity score percentage display
  - Shows only approval/rejection status
  - Displays "O que foi Analisado" (What was analyzed) section
  - Clean, simple user experience
- ✅ **Deployment Configuration:**
  - Autoscale deployment configured
  - Build command: `npm run build`
  - Run command: `node dist/index.cjs`
- ✅ **Routes Fixed and Verified:**
  - "/" → Admin panel with contract management
  - "/c/:token" → Public signing page for clients (now with logo in all phases)
  - "/admin" → Admin panel with customization tabs
  - All routes functional and responsive
- ✅ **Workflow Configured:**
  - Command: `npm run dev`
  - Port: 5000 (0.0.0.0)
  - Type: webview

## Architecture Overview

### Core Flow
1. **Admin Panel** - Customize contracts, branding, colors, fonts, verification page
2. **Generate URL** - Save contract and get shareable link with access token
3. **Client Page** - Open URL → Facial Recognition → Sign Contract
4. **Success** - Contract signed and stored with signature logs

### Recent Changes (December 20, 2025)

#### NEW: Enhanced Verification Page Customization
- **Image Uploads**: Background image, custom icons for verification page
- **Text Customization**: Page title, instructions text
- **Preview Editor**: Real-time preview showing exactly how clients see the verification page
- **Visual Customization**: Colors, fonts, logo size/position for verification flow
- All images stored as base64 in database (verificationBackgroundImage, verificationIconUrl)

#### Migrated from GOV.BR to Facial Recognition
- Replaced GOV.BR OAuth authentication with local facial recognition
- Uses face-api.js for biometric identity verification
- Supports selfie capture and document comparison
- Advanced face comparison with multiple algorithms (Triplet, ArcFace, CosFace, SphereFace)

#### Updated Client Flow
- **ClientContract.tsx** - Facial recognition step before contract signing
- **Index.tsx** - Simplified to use VerificationFlow component
- **ContractStep.tsx** - Removed GOV.BR dependencies, uses client data directly
- Maintained "Adquirir Maleta Digital" progress tracker with facial recognition status

#### Platform Features
- Admin customization: logos, colors, fonts, company name, footer text
- Unique access tokens for each contract
- Signature logs with facial recognition metadata
- Audit trails for compliance
- Multi-step biometric verification

## Project Architecture

### Frontend (React + Vite)
- **Admin Panel** (`/`) - Create and customize contracts
  - Tab 1: Contratos Criados - View, copy URLs, see contract list
  - Tab 2: Dados Cliente - Client information
  - Tab 3: Contrato - Customizations and content
  - Tab 4: Verificação - Verification page customization with:
    - Background image upload
    - Custom icon/logo upload
    - Title and instructions text
    - Colors and fonts
    - Real-time preview
- **Client Signing Page** (`/c/:token`) - Public page for clients
  - Step 1: Facial Recognition (VerificationFlow) - Uses custom branding
  - Step 2: Contract Review and Signing
  - Step 3: Success confirmation
- **Landing Page** (`/`) - Demo flow with facial recognition
- Components: Radix UI + Tailwind CSS
- Vite dev server configured with allowedHosts: true

### Backend (Express + TypeScript)
- `/server/index.ts` - Express server on port 5000 (0.0.0.0)
- `/server/routes.ts` - API endpoints for contracts, users, signatures
- `/server/storage.ts` - PostgreSQL integration with Drizzle ORM
- `/server/db.ts` - Database connection using pg Pool
- `/server/vite.ts` - Vite dev server middleware

### Database (PostgreSQL via Drizzle)
- **users** table - User profiles with facial verification status
- **contracts** table - Contract data with 20+ customization fields:
  - verification_background_image
  - verification_icon_url
  - verification_primary_color
  - verification_secondary_color
  - verification_welcome_text
  - verification_instructions
  - verification_font_family
  - verification_font_size
- **signature_logs** table - Signature activity with biometric data
- **audit_trail** table - Action tracking for compliance

### Verification/Recognition
- **VerificationFlow.tsx** - Multi-step facial recognition process
  - Welcome screen (customizable with background, icon, colors)
  - Selfie capture (with quality checks)
  - Document capture
  - Advanced face comparison
  - Result screen
- **Face Detection** - face-api.js with multiple comparison algorithms:
  - Euclidean distance
  - Cosine similarity
  - Landmark matching
  - Structural comparison
  - Triplet networks
  - ArcFace algorithm
  - CosFace algorithm
  - SphereFace algorithm

## User Preferences
- Portuguese language UI throughout
- PostgreSQL as primary database
- Facial recognition for security
- Real file uploads for logos and backgrounds
- Structured customization fields with live preview
- Access tokens for shareable URLs
- Progress tracking in UI

## Development
- Run: `npm run dev` - Starts Express with Vite middleware
- Database: `npm run db:push` - Push schema changes
- Build: `npm run build` - Production build
- Lint: `npm run lint` - Check code quality

## NEW: Progress Tracker Customization Page (December 20, 2025 - Updated)
- **Location:** Dedicated tab "Progresso" in Admin panel
- **Layout:** 2-column design - editing panel on left, real-time preview on right
- **Customizable fields:**
  - Title: Main heading (e.g., "Assinatura Digital")
  - Subtitle: Description text
  - Step 1 Title & Description: GOV.BR connection text
  - Step 2 Title & Description: Contract signing text
  - Button text: Customize button label
  - Colors: Card background, Button/indicators, Text
  - Typography: Font family and size
- **Preview:** Live side-by-side preview showing exactly how clients see the tracker
- **Data persistence:** All customizations saved with contracts and applied to client URLs

## Deployment
- **Type:** autoscale
- **Build:** `npm run build`
- **Run:** `node dist/index.cjs`
- **Public:** Accessible via Replit's publish feature

## Key Technologies
- **Frontend:** React 18, Vite, Radix UI, Tailwind CSS, React Router, React Query
- **Backend:** Express 5, TypeScript, Node.js
- **Database:** PostgreSQL, Drizzle ORM, Drizzle Kit
- **Biometrics:** face-api.js with advanced algorithms
- **Security:** Facial recognition verification, signature logs, audit trails
- **File Handling:** Base64 encoding for images in database

## Flow Summary
1. Admin customizes verification page (background, icons, colors, text)
2. Admin creates contract with customizations → generates unique token/URL
3. Client receives URL in email/message
4. Client opens URL → must pass facial recognition (selfie + document)
5. Verification page displays admin's custom branding and background
6. Client reviews contract with personalized branding
7. Client signs contract digitally
8. Contract saved with signature logs and audit trail
9. Admin can view all signed contracts with verification metadata

## Next Steps for Enhancement
- Email integration for sending contract URLs
- PDF generation of signed contracts
- Advanced anti-spoofing detection
- Blockchain timestamp verification
- Multi-language support
- Mobile app for contract signing
- WhatsApp integration for contract delivery
- SMS notifications for contract completion
