# 🛒 Supermarket E-Commerce Database Design

## Overview

This document outlines a **best practice database design** for an online supermarket selling packaged goods like dairy products, groceries, beverages, frozen foods, and household items.

---

## 📊 Database Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│    Users     │────▶│    Orders    │────▶│ Order_Items  │
└──────────────┘     └──────────────┘     └──────────────┘
       │                    │                    │
       ▼                    ▼                    ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Addresses   │     │   Payments   │     │   Products   │
└──────────────┘     └──────────────┘     └──────────────┘
                                                │
┌──────────────┐     ┌──────────────┐           │
│  Categories  │────▶│   Brands     │───────────┘
└──────────────┘     └──────────────┘           │
                                                ▼
                                         ┌──────────────┐
                                         │  Inventory   │
                                         └──────────────┘
```

---

## 📋 Complete Table Definitions

### 1. Users

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| user_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| email | VARCHAR(255) | UNIQUE, NOT NULL | Login email |
| password_hash | VARCHAR(255) | NOT NULL | Encrypted password |
| first_name | VARCHAR(100) | NOT NULL | First name |
| last_name | VARCHAR(100) | NOT NULL | Last name |
| phone | VARCHAR(20) | NOT NULL | Contact number |
| role | ENUM('customer', 'admin', 'staff') | DEFAULT 'customer' | User role |
| is_verified | BOOLEAN | DEFAULT FALSE | Email verified |
| is_active | BOOLEAN | DEFAULT TRUE | Account status |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Registration date |
| updated_at | TIMESTAMP | ON UPDATE CURRENT_TIMESTAMP | Last update |

```sql
CREATE TABLE Users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20) NOT NULL,
    role ENUM('customer', 'admin', 'staff') DEFAULT 'customer',
    is_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_email (email),
    INDEX idx_phone (phone)
);
```

---

### 2. Addresses

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| address_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| user_id | INT | FK → Users, NOT NULL | Address owner |
| label | VARCHAR(50) | NULL | Home, Office, etc. |
| address_line1 | VARCHAR(255) | NOT NULL | Street address |
| address_line2 | VARCHAR(255) | NULL | Building, floor |
| city | VARCHAR(100) | NOT NULL | City |
| state | VARCHAR(100) | NOT NULL | State/Province |
| postal_code | VARCHAR(20) | NOT NULL | ZIP code |
| country | VARCHAR(100) | DEFAULT 'Pakistan' | Country |
| latitude | DECIMAL(10,8) | NULL | For delivery routing |
| longitude | DECIMAL(11,8) | NULL | For delivery routing |
| is_default | BOOLEAN | DEFAULT FALSE | Primary address |
| is_active | BOOLEAN | DEFAULT TRUE | Can be used |

```sql
CREATE TABLE Addresses (
    address_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    label VARCHAR(50),
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20) NOT NULL,
    country VARCHAR(100) DEFAULT 'Pakistan',
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    is_default BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    
    FOREIGN KEY (user_id) REFERENCES Users(user_id) ON DELETE CASCADE,
    INDEX idx_user_addresses (user_id)
);
```

---

### 3. Categories

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| category_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| parent_id | INT | FK → Categories, NULL | Parent category |
| name | VARCHAR(100) | NOT NULL | Category name |
| slug | VARCHAR(100) | UNIQUE, NOT NULL | URL-friendly name |
| description | TEXT | NULL | Description |
| image_url | VARCHAR(500) | NULL | Category image |
| icon | VARCHAR(100) | NULL | Icon class/name |
| sort_order | INT | DEFAULT 0 | Display order |
| is_active | BOOLEAN | DEFAULT TRUE | Visibility |

```sql
CREATE TABLE Categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    parent_id INT NULL,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    image_url VARCHAR(500),
    icon VARCHAR(100),
    sort_order INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    
    FOREIGN KEY (parent_id) REFERENCES Categories(category_id) ON DELETE SET NULL,
    INDEX idx_parent (parent_id),
    INDEX idx_slug (slug)
);
```

**Sample Category Structure:**

```
📦 Dairy & Eggs
   ├── 🥛 Milk (Fresh, Flavored, UHT)
   ├── 🧀 Cheese (Cheddar, Mozzarella, Cream)
   ├── 🥚 Eggs
   ├── 🧈 Butter & Margarine
   └── 🍦 Yogurt & Cream

📦 Beverages
   ├── 💧 Water
   ├── 🥤 Soft Drinks
   ├── 🧃 Juices
   └── ☕ Tea & Coffee

📦 Groceries
   ├── 🍚 Rice & Grains
   ├── 🛢️ Cooking Oil
   ├── 🧂 Spices & Seasonings
   └── 🥫 Canned Foods

📦 Frozen Foods
   ├── 🍖 Frozen Meat
   ├── 🐟 Frozen Seafood
   ├── 🥬 Frozen Vegetables
   └── 🍕 Ready-to-Cook

📦 Snacks & Confectionery
📦 Personal Care
📦 Household & Cleaning
📦 Baby Products
```

---

### 4. Brands

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| brand_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| name | VARCHAR(100) | NOT NULL | Brand name |
| slug | VARCHAR(100) | UNIQUE | URL-friendly name |
| logo_url | VARCHAR(500) | NULL | Brand logo |
| description | TEXT | NULL | About the brand |
| is_active | BOOLEAN | DEFAULT TRUE | Status |

```sql
CREATE TABLE Brands (
    brand_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE,
    logo_url VARCHAR(500),
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    
    INDEX idx_slug (slug)
);
```

---

### 5. Products

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| product_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| category_id | INT | FK → Categories | Product category |
| brand_id | INT | FK → Brands, NULL | Product brand |
| sku | VARCHAR(50) | UNIQUE, NOT NULL | Stock Keeping Unit |
| barcode | VARCHAR(50) | UNIQUE, NULL | EAN/UPC barcode |
| name | VARCHAR(255) | NOT NULL | Product name |
| slug | VARCHAR(255) | UNIQUE, NOT NULL | URL-friendly name |
| description | TEXT | NULL | Full description |
| short_description | VARCHAR(500) | NULL | Brief description |
| price | DECIMAL(10,2) | NOT NULL | Selling price |
| compare_price | DECIMAL(10,2) | NULL | Original price (strikethrough) |
| cost_price | DECIMAL(10,2) | NULL | Purchase cost (internal) |
| weight | DECIMAL(10,3) | NULL | Product weight |
| weight_unit | ENUM('g','kg','ml','L','pcs') | DEFAULT 'g' | Weight unit |
| image_url | VARCHAR(500) | NULL | Main image |
| is_active | BOOLEAN | DEFAULT TRUE | Available for sale |
| is_featured | BOOLEAN | DEFAULT FALSE | Show on homepage |
| is_taxable | BOOLEAN | DEFAULT TRUE | Apply tax |
| tax_rate | DECIMAL(5,2) | DEFAULT 0 | Tax percentage |
| min_order_qty | INT | DEFAULT 1 | Minimum quantity |
| max_order_qty | INT | DEFAULT 100 | Maximum quantity |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Created date |
| updated_at | TIMESTAMP | ON UPDATE CURRENT_TIMESTAMP | Last update |

```sql
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    category_id INT NOT NULL,
    brand_id INT,
    sku VARCHAR(50) UNIQUE NOT NULL,
    barcode VARCHAR(50) UNIQUE,
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    short_description VARCHAR(500),
    price DECIMAL(10,2) NOT NULL,
    compare_price DECIMAL(10,2),
    cost_price DECIMAL(10,2),
    weight DECIMAL(10,3),
    weight_unit ENUM('g','kg','ml','L','pcs') DEFAULT 'g',
    image_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    is_featured BOOLEAN DEFAULT FALSE,
    is_taxable BOOLEAN DEFAULT TRUE,
    tax_rate DECIMAL(5,2) DEFAULT 0,
    min_order_qty INT DEFAULT 1,
    max_order_qty INT DEFAULT 100,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (category_id) REFERENCES Categories(category_id),
    FOREIGN KEY (brand_id) REFERENCES Brands(brand_id) ON DELETE SET NULL,
    INDEX idx_category (category_id),
    INDEX idx_brand (brand_id),
    INDEX idx_sku (sku),
    INDEX idx_barcode (barcode),
    INDEX idx_active_featured (is_active, is_featured)
);
```

---

### 6. Product_Images

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| image_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| product_id | INT | FK → Products | Product reference |
| image_url | VARCHAR(500) | NOT NULL | Image URL |
| alt_text | VARCHAR(255) | NULL | SEO alt text |
| sort_order | INT | DEFAULT 0 | Display order |
| is_primary | BOOLEAN | DEFAULT FALSE | Main image |

```sql
CREATE TABLE Product_Images (
    image_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    image_url VARCHAR(500) NOT NULL,
    alt_text VARCHAR(255),
    sort_order INT DEFAULT 0,
    is_primary BOOLEAN DEFAULT FALSE,
    
    FOREIGN KEY (product_id) REFERENCES Products(product_id) ON DELETE CASCADE,
    INDEX idx_product (product_id)
);
```

---

### 7. Inventory (Critical for Supermarket)

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| inventory_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| product_id | INT | FK → Products, UNIQUE | Product reference |
| quantity | INT | NOT NULL, DEFAULT 0 | Available stock |
| reserved_qty | INT | DEFAULT 0 | Reserved for orders |
| low_stock_threshold | INT | DEFAULT 10 | Alert threshold |
| reorder_point | INT | DEFAULT 20 | When to reorder |
| reorder_quantity | INT | DEFAULT 50 | How much to reorder |
| last_restocked | TIMESTAMP | NULL | Last restock date |
| updated_at | TIMESTAMP | ON UPDATE CURRENT_TIMESTAMP | Last update |

```sql
CREATE TABLE Inventory (
    inventory_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT UNIQUE NOT NULL,
    quantity INT NOT NULL DEFAULT 0,
    reserved_qty INT DEFAULT 0,
    low_stock_threshold INT DEFAULT 10,
    reorder_point INT DEFAULT 20,
    reorder_quantity INT DEFAULT 50,
    last_restocked TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (product_id) REFERENCES Products(product_id) ON DELETE CASCADE,
    INDEX idx_low_stock (quantity, low_stock_threshold)
);

-- View: Available stock (total - reserved)
CREATE VIEW Available_Stock AS
SELECT 
    product_id,
    quantity,
    reserved_qty,
    (quantity - reserved_qty) AS available
FROM Inventory;
```

---

### 8. Inventory_Batches (For Expiry Tracking)

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| batch_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| product_id | INT | FK → Products | Product reference |
| batch_number | VARCHAR(100) | NOT NULL | Batch/Lot number |
| quantity | INT | NOT NULL | Quantity in batch |
| cost_price | DECIMAL(10,2) | NULL | Purchase price |
| manufacturing_date | DATE | NULL | Mfg date |
| expiry_date | DATE | NOT NULL | Expiration date ⚠️ |
| received_date | DATE | NOT NULL | When received |
| supplier_id | INT | FK → Suppliers | Supplier |
| status | ENUM('available','expired','sold_out') | DEFAULT 'available' | Batch status |

```sql
CREATE TABLE Inventory_Batches (
    batch_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    batch_number VARCHAR(100) NOT NULL,
    quantity INT NOT NULL,
    cost_price DECIMAL(10,2),
    manufacturing_date DATE,
    expiry_date DATE NOT NULL,
    received_date DATE NOT NULL,
    supplier_id INT,
    status ENUM('available','expired','sold_out') DEFAULT 'available',
    
    FOREIGN KEY (product_id) REFERENCES Products(product_id),
    FOREIGN KEY (supplier_id) REFERENCES Suppliers(supplier_id),
    INDEX idx_product (product_id),
    INDEX idx_expiry (expiry_date),
    INDEX idx_status (status)
);

-- View: Products expiring soon (within 7 days)
CREATE VIEW Expiring_Soon AS
SELECT 
    p.product_id,
    p.name,
    ib.batch_number,
    ib.quantity,
    ib.expiry_date,
    DATEDIFF(ib.expiry_date, CURDATE()) AS days_until_expiry
FROM Inventory_Batches ib
JOIN Products p ON ib.product_id = p.product_id
WHERE ib.status = 'available'
  AND ib.expiry_date BETWEEN CURDATE() AND DATE_ADD(CURDATE(), INTERVAL 7 DAY)
ORDER BY ib.expiry_date;
```

---

### 9. Suppliers

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| supplier_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| name | VARCHAR(255) | NOT NULL | Supplier name |
| contact_person | VARCHAR(100) | NULL | Contact name |
| email | VARCHAR(255) | NULL | Email |
| phone | VARCHAR(20) | NOT NULL | Phone number |
| address | TEXT | NULL | Address |
| payment_terms | VARCHAR(100) | NULL | Net 30, etc. |
| is_active | BOOLEAN | DEFAULT TRUE | Status |

```sql
CREATE TABLE Suppliers (
    supplier_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    contact_person VARCHAR(100),
    email VARCHAR(255),
    phone VARCHAR(20) NOT NULL,
    address TEXT,
    payment_terms VARCHAR(100),
    is_active BOOLEAN DEFAULT TRUE,
    
    INDEX idx_name (name)
);
```

---

### 10. Orders

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| order_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| user_id | INT | FK → Users | Customer |
| address_id | INT | FK → Addresses | Delivery address |
| order_number | VARCHAR(20) | UNIQUE, NOT NULL | ORD-20260113-0001 |
| status | ENUM(...) | NOT NULL | Order status |
| subtotal | DECIMAL(10,2) | NOT NULL | Items total |
| delivery_fee | DECIMAL(10,2) | DEFAULT 0 | Delivery charges |
| tax_amount | DECIMAL(10,2) | DEFAULT 0 | Tax total |
| discount_amount | DECIMAL(10,2) | DEFAULT 0 | Discount applied |
| total | DECIMAL(10,2) | NOT NULL | Final amount |
| coupon_id | INT | FK → Coupons, NULL | Applied coupon |
| notes | TEXT | NULL | Special instructions |
| delivery_date | DATE | NULL | Requested date |
| delivery_slot_id | INT | FK → Delivery_Slots | Time slot |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Order date |
| updated_at | TIMESTAMP | ON UPDATE CURRENT_TIMESTAMP | Last update |

**Order Status Values:**

```
pending → confirmed → processing → packed → out_for_delivery → delivered
                  ↘ cancelled
                  ↘ refunded
```

```sql
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    address_id INT NOT NULL,
    order_number VARCHAR(20) UNIQUE NOT NULL,
    status ENUM(
        'pending',
        'confirmed', 
        'processing',
        'packed',
        'out_for_delivery',
        'delivered',
        'cancelled',
        'refunded'
    ) DEFAULT 'pending',
    subtotal DECIMAL(10,2) NOT NULL,
    delivery_fee DECIMAL(10,2) DEFAULT 0,
    tax_amount DECIMAL(10,2) DEFAULT 0,
    discount_amount DECIMAL(10,2) DEFAULT 0,
    total DECIMAL(10,2) NOT NULL,
    coupon_id INT,
    notes TEXT,
    delivery_date DATE,
    delivery_slot_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (address_id) REFERENCES Addresses(address_id),
    FOREIGN KEY (coupon_id) REFERENCES Coupons(coupon_id),
    FOREIGN KEY (delivery_slot_id) REFERENCES Delivery_Slots(slot_id),
    INDEX idx_user (user_id),
    INDEX idx_status (status),
    INDEX idx_order_number (order_number),
    INDEX idx_created (created_at)
);
```

---

### 11. Order_Items

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| order_item_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| order_id | INT | FK → Orders | Order reference |
| product_id | INT | FK → Products | Product ordered |
| batch_id | INT | FK → Inventory_Batches | Which batch used |
| product_name | VARCHAR(255) | NOT NULL | Name at order time |
| product_sku | VARCHAR(50) | NOT NULL | SKU at order time |
| quantity | INT | NOT NULL | Quantity ordered |
| unit_price | DECIMAL(10,2) | NOT NULL | Price per unit |
| discount | DECIMAL(10,2) | DEFAULT 0 | Item discount |
| tax | DECIMAL(10,2) | DEFAULT 0 | Item tax |
| total | DECIMAL(10,2) | NOT NULL | Line total |

```sql
CREATE TABLE Order_Items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    batch_id INT,
    product_name VARCHAR(255) NOT NULL,
    product_sku VARCHAR(50) NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    discount DECIMAL(10,2) DEFAULT 0,
    tax DECIMAL(10,2) DEFAULT 0,
    total DECIMAL(10,2) NOT NULL,
    
    FOREIGN KEY (order_id) REFERENCES Orders(order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES Products(product_id),
    FOREIGN KEY (batch_id) REFERENCES Inventory_Batches(batch_id),
    INDEX idx_order (order_id)
);
```

---

### 12. Payments

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| payment_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| order_id | INT | FK → Orders | Order reference |
| method | ENUM(...) | NOT NULL | Payment method |
| status | ENUM(...) | NOT NULL | Payment status |
| amount | DECIMAL(10,2) | NOT NULL | Amount paid |
| transaction_id | VARCHAR(255) | NULL | Gateway transaction ID |
| gateway_response | JSON | NULL | Full gateway response |
| paid_at | TIMESTAMP | NULL | Payment timestamp |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Created date |

```sql
CREATE TABLE Payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    method ENUM('cod', 'card', 'wallet', 'bank_transfer', 'jazzcash', 'easypaisa') NOT NULL,
    status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    amount DECIMAL(10,2) NOT NULL,
    transaction_id VARCHAR(255),
    gateway_response JSON,
    paid_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    INDEX idx_order (order_id),
    INDEX idx_status (status)
);
```

---

### 13. Delivery_Slots

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| slot_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| date | DATE | NOT NULL | Delivery date |
| start_time | TIME | NOT NULL | Slot start |
| end_time | TIME | NOT NULL | Slot end |
| max_orders | INT | NOT NULL | Capacity |
| booked_count | INT | DEFAULT 0 | Orders booked |
| is_active | BOOLEAN | DEFAULT TRUE | Available |

```sql
CREATE TABLE Delivery_Slots (
    slot_id INT PRIMARY KEY AUTO_INCREMENT,
    date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    max_orders INT NOT NULL DEFAULT 50,
    booked_count INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    
    UNIQUE KEY unique_slot (date, start_time, end_time),
    INDEX idx_date (date),
    INDEX idx_available (date, is_active)
);

-- Example slots
-- 09:00 - 12:00 (Morning)
-- 12:00 - 15:00 (Afternoon)
-- 15:00 - 18:00 (Evening)
-- 18:00 - 21:00 (Night)
```

---

### 14. Shopping_Cart

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| cart_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| user_id | INT | FK → Users | Cart owner |
| product_id | INT | FK → Products | Product in cart |
| quantity | INT | NOT NULL, DEFAULT 1 | Quantity |
| added_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | When added |

```sql
CREATE TABLE Shopping_Cart (
    cart_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES Users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES Products(product_id) ON DELETE CASCADE,
    UNIQUE KEY unique_cart_item (user_id, product_id),
    INDEX idx_user (user_id)
);
```

---

### 15. Coupons

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| coupon_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| code | VARCHAR(50) | UNIQUE, NOT NULL | Coupon code |
| description | VARCHAR(255) | NULL | Description |
| discount_type | ENUM('percentage','fixed') | NOT NULL | Discount type |
| discount_value | DECIMAL(10,2) | NOT NULL | Amount/Percentage |
| min_order_amount | DECIMAL(10,2) | DEFAULT 0 | Minimum order |
| max_discount | DECIMAL(10,2) | NULL | Cap for percentage |
| usage_limit | INT | NULL | Total uses allowed |
| usage_per_user | INT | DEFAULT 1 | Uses per user |
| used_count | INT | DEFAULT 0 | Times used |
| start_date | DATE | NOT NULL | Valid from |
| end_date | DATE | NOT NULL | Valid until |
| is_active | BOOLEAN | DEFAULT TRUE | Status |

```sql
CREATE TABLE Coupons (
    coupon_id INT PRIMARY KEY AUTO_INCREMENT,
    code VARCHAR(50) UNIQUE NOT NULL,
    description VARCHAR(255),
    discount_type ENUM('percentage', 'fixed') NOT NULL,
    discount_value DECIMAL(10,2) NOT NULL,
    min_order_amount DECIMAL(10,2) DEFAULT 0,
    max_discount DECIMAL(10,2),
    usage_limit INT,
    usage_per_user INT DEFAULT 1,
    used_count INT DEFAULT 0,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    
    INDEX idx_code (code),
    INDEX idx_dates (start_date, end_date)
);
```

---

### 16. Coupon_Usage

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| usage_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| coupon_id | INT | FK → Coupons | Coupon used |
| user_id | INT | FK → Users | User who used |
| order_id | INT | FK → Orders | Order applied to |
| used_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | When used |

```sql
CREATE TABLE Coupon_Usage (
    usage_id INT PRIMARY KEY AUTO_INCREMENT,
    coupon_id INT NOT NULL,
    user_id INT NOT NULL,
    order_id INT NOT NULL,
    used_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (coupon_id) REFERENCES Coupons(coupon_id),
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    INDEX idx_coupon_user (coupon_id, user_id)
);
```

---

### 17. Wishlists

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| wishlist_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| user_id | INT | FK → Users | Wishlist owner |
| product_id | INT | FK → Products | Saved product |
| added_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | When added |

```sql
CREATE TABLE Wishlists (
    wishlist_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES Users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES Products(product_id) ON DELETE CASCADE,
    UNIQUE KEY unique_wishlist_item (user_id, product_id),
    INDEX idx_user (user_id)
);
```

---

### 18. Reviews

| Column | Data Type | Constraints | Description |
|--------|-----------|-------------|-------------|
| review_id | INT | PK, AUTO_INCREMENT | Unique identifier |
| product_id | INT | FK → Products | Reviewed product |
| user_id | INT | FK → Users | Reviewer |
| order_id | INT | FK → Orders | Verified purchase |
| rating | TINYINT | CHECK (1-5) | Star rating |
| title | VARCHAR(255) | NULL | Review title |
| comment | TEXT | NULL | Review text |
| is_verified | BOOLEAN | DEFAULT FALSE | Verified purchase |
| is_approved | BOOLEAN | DEFAULT FALSE | Admin approved |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Review date |

```sql
CREATE TABLE Reviews (
    review_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    user_id INT NOT NULL,
    order_id INT,
    rating TINYINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title VARCHAR(255),
    comment TEXT,
    is_verified BOOLEAN DEFAULT FALSE,
    is_approved BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (product_id) REFERENCES Products(product_id),
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    UNIQUE KEY unique_review (product_id, user_id, order_id),
    INDEX idx_product (product_id),
    INDEX idx_approved (is_approved)
);
```

---

## 🔗 Entity Relationship Diagram

```
                              ┌────────────┐
                              │  Suppliers │
                              └─────┬──────┘
                                    │
┌──────────┐    ┌──────────┐   ┌────▼───────────┐
│  Brands  │───▶│ Products │◀──│Inventory_Batches│
└──────────┘    └────┬─────┘   └────────────────┘
                     │
┌──────────┐         │         ┌──────────────┐
│Categories│─────────┤         │   Inventory  │
└──────────┘         │         └──────────────┘
                     │                ▲
                     ▼                │
              ┌────────────┐          │
              │Product_Imgs│          │
              └────────────┘          │
                                      │
┌──────────┐  ┌──────────┐  ┌────────────────┐
│  Users   │─▶│  Orders  │─▶│  Order_Items   │
└────┬─────┘  └────┬─────┘  └────────────────┘
     │             │
     │             ▼
     │        ┌──────────┐
     │        │ Payments │
     │        └──────────┘
     │
     ├──▶ Addresses
     ├──▶ Shopping_Cart
     ├──▶ Wishlists
     └──▶ Reviews
```

---

## 🛠️ Key SQL Queries for Supermarket Operations

### Check Stock Availability

```sql
SELECT 
    p.product_id,
    p.name,
    p.price,
    i.quantity AS total_stock,
    i.reserved_qty,
    (i.quantity - i.reserved_qty) AS available
FROM Products p
JOIN Inventory i ON p.product_id = i.product_id
WHERE p.is_active = TRUE
  AND (i.quantity - i.reserved_qty) > 0;
```

### Low Stock Alert

```sql
SELECT 
    p.product_id,
    p.name,
    p.sku,
    i.quantity,
    i.low_stock_threshold,
    i.reorder_point
FROM Products p
JOIN Inventory i ON p.product_id = i.product_id
WHERE i.quantity <= i.low_stock_threshold;
```

### Products Expiring Soon

```sql
SELECT 
    p.name,
    b.batch_number,
    b.quantity,
    b.expiry_date,
    DATEDIFF(b.expiry_date, CURDATE()) AS days_left
FROM Inventory_Batches b
JOIN Products p ON b.product_id = p.product_id
WHERE b.expiry_date <= DATE_ADD(CURDATE(), INTERVAL 7 DAY)
  AND b.status = 'available'
ORDER BY b.expiry_date;
```

### Reserve Inventory (When Order Placed)

```sql
-- Start transaction
START TRANSACTION;

-- Reserve stock
UPDATE Inventory 
SET reserved_qty = reserved_qty + @qty
WHERE product_id = @product_id
  AND (quantity - reserved_qty) >= @qty;

-- Check if update was successful
IF ROW_COUNT() = 0 THEN
    ROLLBACK;
    -- Return "Insufficient stock" error
ELSE
    COMMIT;
END IF;
```

### FIFO Batch Selection (First Expiry First Out)

```sql
SELECT batch_id, quantity, expiry_date
FROM Inventory_Batches
WHERE product_id = @product_id
  AND status = 'available'
  AND quantity > 0
ORDER BY expiry_date ASC
LIMIT 1;
```

---

## 📊 Useful Views

```sql
-- Product listing with stock status
CREATE VIEW Product_Catalog AS
SELECT 
    p.product_id,
    p.name,
    p.slug,
    p.price,
    p.compare_price,
    p.image_url,
    c.name AS category,
    b.name AS brand,
    COALESCE(i.quantity - i.reserved_qty, 0) AS available_stock,
    CASE 
        WHEN (i.quantity - i.reserved_qty) <= 0 THEN 'Out of Stock'
        WHEN (i.quantity - i.reserved_qty) <= i.low_stock_threshold THEN 'Low Stock'
        ELSE 'In Stock'
    END AS stock_status
FROM Products p
LEFT JOIN Categories c ON p.category_id = c.category_id
LEFT JOIN Brands b ON p.brand_id = b.brand_id
LEFT JOIN Inventory i ON p.product_id = i.product_id
WHERE p.is_active = TRUE;

-- Order summary
CREATE VIEW Order_Summary AS
SELECT 
    o.order_id,
    o.order_number,
    o.status,
    o.total,
    o.created_at,
    CONCAT(u.first_name, ' ', u.last_name) AS customer_name,
    u.phone,
    CONCAT(a.address_line1, ', ', a.city) AS delivery_address,
    COUNT(oi.order_item_id) AS items_count
FROM Orders o
JOIN Users u ON o.user_id = u.user_id
JOIN Addresses a ON o.address_id = a.address_id
LEFT JOIN Order_Items oi ON o.order_id = oi.order_id
GROUP BY o.order_id;
```

---

## ⚠️ Supermarket-Specific Best Practices

### 1. **Expiry Date Management**

- Track batches with FEFO (First Expiry, First Out)
- Automated alerts for near-expiry products
- Discount automation for products nearing expiry

### 2. **Inventory Accuracy**

- Use `reserved_qty` to prevent overselling
- Transaction-based stock updates
- Regular stock reconciliation

### 3. **Delivery Slot Management**

- Pre-generate slots for upcoming days
- Capacity limits per slot
- Block past slots automatically

### 4. **Price Management**

- `price` for current selling price
- `compare_price` for original/MRP
- `cost_price` for profit calculation

---

## 📈 Performance Indexes Summary

```sql
-- Critical indexes for performance
CREATE INDEX idx_products_category ON Products(category_id, is_active);
CREATE INDEX idx_products_brand ON Products(brand_id);
CREATE INDEX idx_inventory_stock ON Inventory(product_id, quantity);
CREATE INDEX idx_batches_expiry ON Inventory_Batches(expiry_date, status);
CREATE INDEX idx_orders_user_status ON Orders(user_id, status);
CREATE INDEX idx_orders_date ON Orders(created_at);
CREATE INDEX idx_cart_user ON Shopping_Cart(user_id);
```

---

## 🗃️ Summary

| Table | Purpose |
|-------|---------|
| Users | Customer accounts |
| Addresses | Delivery locations |
| Categories | Product organization |
| Brands | Product brands |
| Products | Product catalog |
| Product_Images | Multiple product photos |
| Inventory | Stock levels |
| Inventory_Batches | Expiry tracking |
| Suppliers | Vendor information |
| Orders | Customer orders |
| Order_Items | Order line items |
| Payments | Payment records |
| Delivery_Slots | Time slot booking |
| Shopping_Cart | Cart items |
| Coupons | Discount codes |
| Coupon_Usage | Usage tracking |
| Wishlists | Saved items |
| Reviews | Product reviews |

**Total: 18 Tables**

---

*Document created: January 13, 2026*  
*Version: 2.0 - Supermarket Edition*
