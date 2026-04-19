# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Japanese unit price comparison web application (単価比較アプリ) that helps users compare products by their unit prices. The app allows users to input volume/quantity and price for two products and determines which offers better value.

## Development Setup

This is a single-file HTML application with no build process or dependencies. Development can be done by:

1. Open `index.html` directly in a web browser
2. Use a local development server for testing (e.g., `python -m http.server` or `npx serve`)
3. No compilation, bundling, or package management required

## Architecture

### Single-File Structure
- **index.html**: Contains all HTML, CSS, and JavaScript in a single file
- **Progressive Web App (PWA)**: Dynamically creates service worker and manifest
- **Self-contained**: No external dependencies or build tools

### Key Components

#### UnitPriceCalculator Class
- Main application controller (`index.html:343-692`)
- Handles product data management, numpad interactions, and price calculations
- Methods:
  - `showNumpad()`: Displays calculator overlay for input
  - `updateProductData()`: Updates product values and triggers calculations
  - `compareProducts()`: Performs unit price comparison and displays results

#### Custom Numpad Interface
- Touch-friendly calculator overlay (`index.html:302-340`)
- Supports basic arithmetic operations
- Mobile-optimized with proper touch event handling

#### PWA Features
- Service worker registration (`index.html:659-691`)
- Manifest generation (`index.html:699-720`)
- Offline functionality through caching

### Styling Architecture
- CSS-in-HTML with modern design patterns
- Responsive layout optimized for mobile devices
- Uses CSS Grid for numpad layout
- Gradient backgrounds and modern UI elements

## Key Functionality

### Input System
- Custom numpad replaces standard input fields for better mobile experience
- Arithmetic calculator functionality built into input system
- Real-time validation and formatting

### Comparison Logic
- Calculates unit price as `price / volume`
- Highlights winning product with visual indicators
- Shows percentage savings and winner badges
- Handles edge cases (zero values, incomplete inputs)

### PWA Implementation
- Dynamically creates service worker and manifest files
- Uses blob URLs for runtime asset generation
- Offline-first caching strategy

## Development Notes

- All code is contained in a single HTML file for simplicity
- No external frameworks or libraries used
- Japanese language interface (labels, messages, comments)
- Designed for mobile-first usage with touch interactions
- Uses modern JavaScript ES6+ features (classes, async/await, arrow functions)