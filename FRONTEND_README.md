# Dairy Management System - Frontend

A React-based frontend application for managing dairy operations, including milk entry recording, daily milk tracking, and bill generation.

## Features

- **Dashboard**: Overview of key metrics and recent activities
- **Milk Entry**: Record new milk entries with farmer details and quality parameters
- **Daily Milk**: View and manage daily milk records
- **Bill Management**: Generate and manage bills for farmers
- **Export**: Export data to Excel and PDF formats

## Project Structure

```
src/
├── components/          # Reusable React components
│   ├── Navbar.js
│   ├── MilkEntryForm.js
│   ├── MilkTable.js
│   └── BillSummary.js
├── pages/              # Page components
│   ├── DashboardPage.js
│   ├── MilkEntryPage.js
│   ├── DailyMilkPage.js
│   └── BillPage.js
├── services/           # API service functions
│   ├── api.js
│   ├── milkEntryService.js
│   ├── billService.js
│   └── exportService.js
├── utils/              # Utility functions
│   ├── calculateAmount.js
│   ├── exportToExcel.js
│   └── exportToPDF.js
├── styles/             # CSS files
├── App.js              # Main App component with routing
└── index.js            # Entry point
```

## Installation

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   ```

4. Update the `REACT_APP_API_URL` in `.env` to match your backend URL

## Running the Application

### Development Mode
```bash
npm start
```
The application will run on `http://localhost:3000`

### Production Build
```bash
npm run build
```

### Running Tests
```bash
npm test
```

## Environment Variables

- `REACT_APP_API_URL`: Backend API base URL (default: `http://localhost:5000/api`)

## Dependencies

- **react**: UI library
- **react-router-dom**: Client-side routing
- **axios**: HTTP client for API calls
- **xlsx**: Excel file generation
- **html2pdf.js**: PDF generation

## API Integration

The frontend communicates with the backend through the following services:

- `milkEntryService.js`: Milk entry CRUD operations
- `billService.js`: Bill generation and management
- `exportService.js`: Export to Excel and PDF

## Component Documentation

### Navbar
Navigation bar component with links to all main pages.

### MilkEntryForm
Form component for recording new milk entries with validation.

### MilkTable
Displays milk entries in a table format with sorting capabilities.

### BillSummary
Shows bill details with export options to PDF and Excel.

## Available Routes

- `/` - Dashboard
- `/milk-entry` - New Milk Entry
- `/daily-milk` - Daily Milk Records
- `/bills` - Bill Management

## Styling

All styling is done with CSS modules and regular CSS files for flexibility.

## Contributing

Please follow the existing code structure and naming conventions when adding new features.

## License

This project is part of the Dairy Management System.
