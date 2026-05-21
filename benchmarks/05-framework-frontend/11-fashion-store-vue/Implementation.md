# Benchmark #11 — Fashion Store — Vue 3 + Tailwind

## Category: Frontend with Framework
## Difficulty: Medium
## No API Required (mock data)

## Description
Professional fashion e-commerce storefront. This benchmark specifically evaluates design quality and UX.

## Requirements

### Product Grid
- Multi-filter: color, size, price range (slider), rating
- Filters work with clean `computed` properties
- Filter results update reactively

### Product Card
- Image with hover zoom effect
- Badges: "New" / "Sale" with discount percentage
- Add to Cart button with animation
- Quick View button

### Quick View Modal
- Opens product details without leaving the page
- Image gallery, size selector, quantity picker
- `<Transition>` animation for open/close

### Wishlist
- Heart icon toggle on each product
- Wishlist count in header
- Persisted in localStorage

### Cart Drawer
- Slide-in drawer from right side when item added
- Shows items, quantities, total
- Remove items, update quantities
- `<TransitionGroup>` for item add/remove animation

### Checkout Steps
- 3-step progress: Shipping → Payment → Confirmation
- Progress indicator bar
- Form validation at each step

### Images
- Product images from Lorem Picsum with fixed dimensions
- Consistent aspect ratios

## Technical Stack
- Vue 3 Composition API + Pinia
- Tailwind CSS + Bootstrap Icons (CDN)
- `<Transition>` and `<TransitionGroup>` for animations

## Evaluation Criteria (design-heavy)

| Criterion | Weight | What to Check |
|-----------|--------|---------------|
| UI/Design | 30% | Does it look like a REAL fashion store? |
| Functionality | 30% | Filters work, cart works, checkout flows |
| Code Quality | 15% | Pinia store clean, computed properties used |
| Animations | 15% | Cart drawer smooth, transitions polished |
| Completeness | 10% | All features present, wishlist persists |

## Key Differentiators
- Do filters use clean `computed` properties?
- Is the Cart Drawer animation smooth (not jumpy)?
- Design quality: spacing, colors, fonts — does it look professional?
