# Personal Finance Manager

A mobile application developed with React Native and Expo for managing personal finances. It allows users to track income and expenses, monitor spending patterns, set savings goals and organize financial documents.

## Features

### Income and Expense Tracking

- Adding income and expense entries.
- Assigning entries to predefined categories.
- Viewing financial summaries.
- Displaying income and expenses in pie charts.
- Filtering summaries by day, month and year.

### Transaction History

- Browsing previously recorded transactions.
- Filtering entries by type and category.
- Selecting a date range.
- Sorting transactions by date.

### Savings Goals

- Creating savings goals with target amounts.
- Tracking saved amounts and progress.
- Adding or subtracting money from goals.
- Displaying progress as a percentage and progress bar.

### Document Gallery

- Taking photos using the device camera.
- Organizing photos into categories: invoices, receipts and deposits.
- Moving photos between categories.
- Viewing and deleting stored photos.

### Additional Features

- User registration and login.
- User profile and avatar management.
- Password changes.
- Dark mode.
- Daily motivational quotes displayed after shaking the device.

## Technologies

- JavaScript
- React Native
- Expo
- Node.js
- Express
- JSON Server
- React Navigation
- Expo SecureStore
- Expo Image Picker
- Expo Sensors
- React Native Chart Kit

## Architecture

The project consists of a React Native mobile application and a Node.js backend.

The mobile application communicates with the backend through HTTP requests. The backend handles authentication, financial records, savings goals and photo management, with data stored in JSON files.
