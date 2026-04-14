# Multi-Restaurant Basket / Combined Checkout

## 1. Objective

Enable customers to order from multiple restaurants in a single checkout flow on Zomato, improving convenience, increasing average order value, and reducing drop-off for group orders or mixed cuisine occasions.

## 2. Motivation

- Customers often want food from more than one restaurant for gatherings, mixed preferences, or combo meals.
- Current single-restaurant checkout forces multiple separate orders, increasing friction and total delivery fees.
- Offering a combined order experience strengthens Zomato’s position vs competitors and increases order frequency.

## 3. Success Metrics

**Primary:**
- Conversion rate for multi-restaurant orders
- Average order value (AOV)
- Number of baskets containing >1 restaurant
- Lift in order frequency for users exposed to feature

**Secondary:**
- Customer satisfaction / NPS for checkout experience
- Delivery completion rate for combined orders
- Per-order delivery fee revenue and cost ratio

## 4. Scope

### In scope
- Customer-facing UX for browsing, carting, and checking out items from multiple restaurants.
- Backend support for split order processing and payment aggregation.
- Delivery assignment logic to allow multi-restaurant pickup/delivery coordination.
- UI/UX for displaying estimated delivery time, separate preparation times, and fees.
- Order tracking across multiple restaurants in a single view.
- Merchant and delivery partner workflows for split fulfillment.

### Out of scope
- Dark store / grocery multi-source orders.
- Multiple kitchens within a single restaurant.
- Third-party marketplace ordering beyond restaurant partners.

## 5. User Personas

- **Group orderer:** planning meals for friends/family with different preferences.
- **Multi-cuisine fan:** wants samosa + sushi + desserts in one transaction.
- **Office orderer:** consolidates orders from multiple vendors for a team delivery.
- **Time-sensitive user:** wants one checkout and payment, even if items come from different kitchens.

## 6. User Stories

### Core stories
1. As a user, I want to add items from multiple restaurants into one cart so I can checkout once.
2. As a user, I want to see the restaurant source, ETA, and fee for each item in a combined order.
3. As a user, I want to pay once and still receive clear order updates for each restaurant.
4. As a user, I want to know if restaurants are too far apart / unavailable for combined delivery.

### Edge stories
5. As a user, I want the system to prevent adding items from restaurants that cannot be combined due to delivery constraints.
6. As a user, I want to choose separate delivery preferences if one restaurant offers pickup and another delivery.
7. As a user, I want refunds and cancellations to be handled correctly when one restaurant item fails.

## 7. Requirements

### Functional Requirements

- FR1: Cart must support multiple restaurants and clearly group items by restaurant.
- FR2: Checkout must calculate and display:
  - total item cost
  - individual restaurant delivery fees
  - total delivery fee
  - service fee / taxes
  - combined final pay amount
- FR3: System must evaluate whether multiple restaurants can be delivered together based on distance, time, and partner availability.
- FR4: Order placement must create separate sub-orders per restaurant while linking them under one combined order ID.
- FR5: Order confirmation must show per-restaurant status and a combined view.
- FR6: Delivery partner assignment must support:
  - single courier pickup from multiple restaurants
  - separate couriers if needed, with aggregated tracking
- FR7: Cancellation/refund flows must handle partial and full cancellations across restaurants.
- FR8: Merchant dashboards must show that the order is part of a combined basket and any special handling instructions.
- FR9: Notifications must reflect each restaurant’s preparation and dispatch events.

### Non-functional Requirements

- NFR1: Checkout performance should remain under 2 seconds for cart updates.
- NFR2: Order reliability must be at least 99.5% for multi-restaurant baskets.
- NFR3: UX clarity is essential: no ambiguity on which items belong to which restaurant.
- NFR4: Payment flow must be secure and PCI compliant.
- NFR5: Scalability to handle multi-restaurant queueing for peak hours.

## 8. User Experience

### Workflow
1. User browses restaurants.
2. User adds item from Restaurant A.
3. User searches for another restaurant or is guided by “Add from another restaurant”.
4. User adds item from Restaurant B.
5. The cart updates to show:
   - Restaurant A section
   - Restaurant B section
   - combined totals
6. User reviews checkout screen with:
   - separate restaurant ETAs
   - separate delivery fees
   - combined pay button
7. User places order and sees:
   - combined order summary
   - individual restaurant preparation status
   - delivery tracking for each leg

### Key UI elements
- Multi-restaurant badge on cart icon
- Grouping cards by restaurant with logos
- Warning if selected restaurants cannot be combined
- Estimated combined delivery time based on the slowest leg
- Clear “1 payment, multiple kitchens” messaging
- Progress timeline for each restaurant

## 9. Business Rules

- Only restaurants within a feasible delivery radius of each other may be combined.
- Restaurants must be open and accepting orders.
- Platform may apply additional delivery fee or handling fee for multi-source orders.
- Some premium restaurants may be excluded if they require dedicated delivery.
- Combined orders should preferentially use one courier if beneficial.

## 10. Constraints & Assumptions

- Zomato has or can build backend support for order multiplexing and split processing.
- Delivery logistics system can support multi-stop routing.
- Merchant acceptance of combined orders is operationally feasible.
- Customers understand that items from different restaurants may arrive separately.

## 11. Risks

- Increased operational complexity for delivery assignment.
- Customer confusion if separate restaurants have different ETAs.
- Higher cancellation/refund complexity.
- Restaurant partners may reject multi-source orders due to scheduling conflicts.
- Potential cost increase if multiple couriers are required.

## 12. Dependencies

- Order management system update for combined order IDs.
- Delivery routing / dispatch engine enhancement.
- Cart and checkout UI redesign.
- Merchant portal update for combined order notifications.
- Payment gateway support for one consolidated settlement per customer.
- Customer support workflows for split deliveries.

## 13. Launch Plan

### Phase 1: Pilot
- Launch in a limited city with high demand.
- Restrict to compatible restaurant pairs and short distances.
- Monitor performance, customer feedback, and delivery reliability.

### Phase 2: Expansion
- Add more cities and restaurant categories.
- Improve routing to support more complex multi-stop flows.
- Introduce smarter recommendations for compatible restaurants.

### Phase 3: Optimization
- Personalize “Add from another restaurant” suggestions.
- Use machine learning to recommend best combination partners.
- Optimize fee and ETA estimates.

## 14. Metrics to Track Post-launch

- Multi-restaurant order adoption rate
- Conversion rate vs standard order
- Delivery success rate for combined orders
- Customer support tickets related to combined baskets
- Average time between first restaurant dispatch and final delivery
- Revenue per order and delivery profit margin

## 15. Open Questions

- Should the feature allow combining pickup and delivery in the same cart?
- How should we treat loyalty points / promotions across multiple restaurants?
- What is the optimal fee model: combined fee, per-restaurant fee, or a flat surcharge?
- How should refunds be communicated when only one restaurant item is cancelled?
