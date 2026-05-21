# Benchmark #2 — E-Commerce Store (Session-based Cart)

## Category: Laravel + Blade (web.php)
## Difficulty: Medium

## Description
A digital products store with session-based shopping cart and mock payment checkout.

## Requirements

### Product Listing
- Products page with live search (Alpine.js or Livewire)
- Product cards with image, name, price

### Shopping Cart (Session-based)
- Add / remove / update quantity — NO database for cart
- Cart persists across page navigation via Session
- Cart summary in header with item count badge

### Checkout
- Form with validation: name, email, fake credit card (Luhn algorithm check)
- Generate random order reference: `ORD-XXXX-XXXX`
- Save Order model after successful payment

### Order Model
- Store product data as JSON column (prevents cascade deletion issues)
- Order status tracking
- `/order/{ref}` page to track order

### Email Confirmation
- Mailable class for order confirmation
- Use `MAIL_MAILER=log` or MailHog
- Professional HTML email template (not raw HTML)

## Technical Stack
- Laravel 11+
- Sessions without authentication
- Eloquent with JSON column for order items
- `Queue::fake()` in testing or `MAIL_MAILER=log`

## Evaluation Criteria

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| Functionality | 40% | Cart works, checkout completes, order saves |
| Code Quality | 20% | Session handling clean, Luhn validation correct |
| UI/Design | 15% | Store looks professional |
| Completeness | 15% | Email template, order tracking, search |
| Edge Cases | 10% | Race condition in stock, empty cart handling |

## Key Differentiators
- Does the model understand manual Session management?
- Does it handle race conditions in stock (simultaneous orders)?
- Is the Mailable template professional or raw HTML?
