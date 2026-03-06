# AI WhatsApp Restaurant Bot (n8n Automation)

An AI-powered WhatsApp food ordering assistant built using n8n, Google Gemini, and Google Sheets that allows customers to place food orders, check menu availability, ask FAQs, and track order status directly through WhatsApp.

The bot automates restaurant communication and order management by integrating WhatsApp messaging, AI responses, and Google Sheets storage.

# Features
WhatsApp Ordering System

Customers can interact with the restaurant through WhatsApp to:

Place food orders

Check menu availability

Ask common questions

Track order status

AI Chat Assistant

The system uses Google Gemini AI to act as a smart restaurant assistant that:

Understands customer messages

Guides users through the ordering process

Provides quick answers to FAQs

Maintains conversational context

Inventory Checking

Before confirming an order, the bot checks the Inventory sheet in Google Sheets.

If item is available → order confirmed

If item is unavailable → bot suggests available alternatives

Automated Order Recording

Confirmed orders are automatically saved in Google Sheets, including:

Customer name

Food item

Quantity

Order status

Description

This helps restaurant owners manage orders easily without manual entry.

Order & Stock Tracking

Customers can:

Check order status

Check food availability

View available menu items

All information is retrieved dynamically from Google Sheets.

# Workflow Architecture

The automation workflow is built using n8n nodes.

Flow:

WhatsApp Trigger
       │
       ▼
   AI Agent
       │
 ┌─────┼───────────────┐
 │     │               │
 ▼     ▼               ▼
Gemini AI        Google Sheets
(Chat Model)      (Inventory / Orders)
       │
       ▼
Send WhatsApp Message
# n8n Workflow Components
Node	Purpose
WhatsApp Trigger	Receives customer messages
AI Agent	Processes conversation logic
Google Gemini Chat Model	Generates intelligent responses
Simple Memory	Maintains chat context
Google Sheets (Inventory)	Checks available food items
Google Sheets (Orders)	Stores confirmed orders
Send Message	Sends reply back to WhatsApp
# Order Flow

1️⃣ Customer sends a message on WhatsApp
2️⃣ AI assistant welcomes the user

Example:

Welcome to Naveen Restaurant 🍽️  
How can I help you today?

- Place an order
- FAQ / Information
- Check order / stock
Placing an Order

The bot collects details step by step:

Customer name

Food item

Quantity

Then checks the Inventory sheet.

If available:

Your order for *Pizza* (2) is confirmed ✅

If unavailable:

Sorry, *Pizza* is out of stock ❌  
Available items: Burger, Sandwich, Pasta

Confirmed orders are stored in Google Sheets.

# Google Sheets Structure
Inventory Sheet
Item	Quantity
Pizza	10
Burger	15
Pasta	8
Orders Sheet
Name	Item	Quantity	Status	Description
Naveen	Pizza	2	Confirmed	Order accepted
FAQ Support

Customers can ask questions like:

Delivery time

Payment methods

Restaurant hours

Example response:

Delivery time is around 30 minutes 🚚
Order Status Checking

Customers can check their order status.

Example:

Order Status: Confirmed

Possible statuses:

Confirmed

Rejected

Cancelled

Delivered

Cancel Order Handling

For cancellations the bot responds politely:

Sorry 🙏 I cannot cancel orders directly.

Please call the restaurant owner first and inform them.

Owner Contact: +95 1224567890
# Technologies Used

n8n – workflow automation

Google Gemini AI – conversational intelligence

WhatsApp API – messaging interface

Google Sheets – order and inventory database

# Example Use Cases

This system can help:

Small restaurants automate WhatsApp ordering

Reduce manual order taking

Manage inventory efficiently

Provide 24/7 customer support

# Future Improvements

Possible upgrades:

Payment integration

Multi-language support

Delivery tracking

Admin dashboard

Menu image support

Voice ordering

# License

This project is created for learning and demonstration purposes.
