---
title: "Store Manager"
thumb: /assets/img/projects/store-manager/banner.jpg
status: in-progress
tags:
  - Mobile
  - Business app
engine: "Flutter"
tools:
  - Flutter
  - Dart
  - Firebase Auth
  - Cloud Firestore
company: "Client project"
role: "Solo Developer"
start: "Nov 2026"
end: ""
summary: "Business app for a retail store (Flutter, Dart)"
bullets:
  - "Order and delivery tracking for a card-game store: ordered, received and pending units per product, filters by distributor, date and product, and product lookup by name or EAN barcode."
  - "Cloud Firestore backend behind a repository layer; security rules keep each store's data private to its members, with join codes and staff roles."
  - "Pure-Dart business logic (EAN validation, stock calculations, order filtering, product search) covered by unit tests."
tech_notes: "Anonymous Firebase sign-in gives every user a real id from day one, and can later be linked to email and password without losing data."
demo: ""
# Screenshots use the app's built-in sample data (no client data)
media:
  - type: image
    src: /assets/img/projects/store-manager/01-orders.jpg
    caption: "Orders by distributor"
    portrait: true
  - type: image
    src: /assets/img/projects/store-manager/02-order.jpg
    caption: "Order detail: ordered, received and pending units"
    portrait: true
  - type: image
    src: /assets/img/projects/store-manager/04-inventory.jpg
    caption: "Inventory by category"
    portrait: true
  - type: image
    src: /assets/img/projects/store-manager/03-calendar.jpg
    caption: "Store events calendar"
    portrait: true
links:
  - label: "Live demo (guest, store code DEMO)"
    url: "https://storemanager.ajproductions.dev"
  - label: "GitHub"
    url: "https://github.com/BfknR/store_manager"
order: 3
---
