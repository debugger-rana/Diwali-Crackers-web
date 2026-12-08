# Diwali Crackers Shop

A festive online catalog built to help a local vendor showcase their products and make it easier for customers to place Diwali orders.

**Live website:** [diwali-crackers-web.onrender.com](https://diwali-crackers-web.onrender.com)  
**GitHub repository:** [debugger-rana/Diwali-Crackers-web](https://github.com/debugger-rana/Diwali-Crackers-web)

## Features

- Browse products by category.
- Add products to a cart and review quantities and totals.
- Enter delivery details and review an order before placing it.
- Send the order to the vendor through a prefilled WhatsApp message.
- Responsive layout with festive Diwali styling.

## How ordering works

The site does not process payments or submit orders to its own server. When a customer chooses **Place Order via WhatsApp**, the site opens WhatsApp with the order and delivery details filled in. The customer reviews and sends that message to contact the vendor, who can confirm availability and delivery.

## Run locally

### Requirements

- Node.js
- npm

### Setup

```bash
git clone https://github.com/debugger-rana/Diwali-Crackers-web.git
cd Diwali-Crackers-web
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

### Production build

```bash
npm run build
npm run preview
```

## Built with

- React
- TypeScript
- Vite
- Tailwind CSS

## Purpose and responsible use

This project aims to support local businesses by giving a vendor a simple online storefront for the Diwali season. Product availability, pricing, delivery, and order confirmation should be checked directly with the vendor. Customers and vendors should follow applicable laws, product restrictions, and safety guidance when buying, selling, or using fireworks.
