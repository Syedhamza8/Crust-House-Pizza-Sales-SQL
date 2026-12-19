# Crust House — Pizza Sales SQL Analysis

MySQL analysis project on the **Crust House** (`crusthouse`) pizza sales dataset, covering schema setup, 13 business questions, query outputs, and a slide deck export (`Crust_House_SQL_Project.pdf`).

## Database Schema
- `orders` — Order-level records (`order_id`, `order_date`, `order_time`)
- `order_details` — Line items per order (`order_details_id`, `order_id`, `pizza_id`, `quantity`)
- `pizzas` — Pizza variants, sizes, and pricing (`pizza_id`, `pizza_type_id`, `size`, `price`)
- `pizza_types` — Menu names and categories (`pizza_type_id`, `name`, `category`)

## Key Highlights
- **Total orders:** 21,350[cite: 2]
- **Total revenue:** $817,860.05[cite: 3]
- **Highest-priced pizza:** The Greek Pizza ($35.95)[cite: 4]
- **Most common size:** L (18,526 order lines)[cite: 5]
- **Top category by quantity:** Classic (14,888)[cite: 7]
- **Top pizza by revenue:** The Thai Chicken Pizza ($43,434.25)[cite: 11]

## Questions Covered (Q1–Q13)
1. Total number of orders placed (`orders`)[cite: 2]
2. Total revenue generated from pizza sales[cite: 3]
3. Highest-priced pizza[cite: 4]
4. Most common pizza size ordered[cite: 5]
5. Top 5 most ordered pizza types by quantity[cite: 6]
6. Total quantity ordered per pizza category[cite: 7]
7. Distribution of orders by hour of the day[cite: 8]
8. Category-wise distribution of pizzas[cite: 9]
9. Average number of pizzas ordered per day[cite: 10]
10. Top 3 pizza types by revenue[cite: 11]
11. Percentage contribution of each pizza category to total revenue[cite: 12]
12. Cumulative revenue over time[cite: 13]
13. Top pizza types by revenue per category (window ranking)[cite: 14]

