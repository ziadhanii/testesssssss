# Supermarket E-Commerce Architecture & Design Docs (TasteBox)

Documentation and architectural specifications for a supermarket e-commerce backend (`TasteBox`), covering mobile API response formats, product pricing & entity modeling, and relational database design.

## Technologies Used

- **C# / .NET** — `ApiResponse<T>` wrapper and `TasteBox.Entities` domain models
- **JSON** — Standardized mobile API response payloads
- **Relational SQL Database** — Normalized e-commerce schema (Users, Orders, Products, Categories, Brands, Inventory, Payments, Addresses)
- **Markdown** — Technical documentation and architecture diagrams

## Project Structure

- [`api_response_structure.md`](./api_response_structure.md) — Standardized mobile API response wrapper (`ApiResponse<T>`) and JSON payload conventions.
- [`product_pricing_explanation.md`](./product_pricing_explanation.md) — Product pricing model, inventory separation, SKU/barcode, tax, and entity design (`TasteBox.Entities`).
- [`supermarket_ecommerce_database.md`](./supermarket_ecommerce_database.md) — Full relational database architecture and table relationships for an online supermarket.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ziadhanii/testesssssss.git
   ```
2. Open any of the Markdown documents above to review the API contracts, entity definitions, or database schema.
