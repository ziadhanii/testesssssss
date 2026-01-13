# 🛒 شرح نظام التسعير للسوبرماركت

## المشكلة في الكود القديم

```csharp
public decimal BaseQuantity { get; set; }
public decimal PricePerBaseQuantity { get; set; }
public decimal? StockQuantity { get; set; }
```

### ❌ المشاكل

| المشكلة | التأثير |
|---------|---------|
| السعر مربوط بالكمية مباشرة | مش مرن |
| الستوك داخل في Product | المفروض يبقى في Inventory منفصل |
| مفيش SKU ولا Barcode | مش احترافي |
| مفيش Brand | مش كامل |
| مفيش Active / Featured | مفيش تحكم |
| مفيش Tax | مش قانوني |
| مفيش Slug للـ SEO | مش صديق لمحركات البحث |
| مفيش Min/Max order | مفيش تحكم في الطلبات |

---

## ✅ الكلاس الجديد الاحترافي

```csharp
namespace TasteBox.Entities;

public class Product : ISoftDelete
{
    public int Id { get; set; }

    // ═══════════════════════════════════════════
    // 📝 Basic Info - المعلومات الأساسية
    // ═══════════════════════════════════════════
    public string Name { get; set; } = string.Empty;
    public string Slug { get; set; } = string.Empty;           // للـ URL
    public string Description { get; set; } = string.Empty;
    public string ImageUrl { get; set; } = string.Empty;

    // ═══════════════════════════════════════════
    // 🔖 Identification - التعريف
    // ═══════════════════════════════════════════
    public string SKU { get; set; } = string.Empty;            // كود المنتج
    public string? Barcode { get; set; }                       // الباركود

    // ═══════════════════════════════════════════
    // ⚖️ Product Type - نوع المنتج
    // ═══════════════════════════════════════════
    public bool IsWeighedProduct { get; set; }                 // هل يباع بالميزان؟

    // ═══════════════════════════════════════════
    // 📦 Unit & Quantity - الوحدة والكمية
    // ═══════════════════════════════════════════
    public decimal? BaseQuantity { get; set; }                 // وزن العبوة (للمعبأ فقط)
    public int UnitId { get; set; }                            // gram / kg / liter / pcs

    // ═══════════════════════════════════════════
    // 💰 Pricing - التسعير
    // ═══════════════════════════════════════════
    public decimal Price { get; set; }                         // سعر العبوة أو سعر الكيلو
    public decimal? ComparePrice { get; set; }                 // السعر قبل الخصم (MRP)
    public decimal? CostPrice { get; set; }                    // سعر الشراء من المورد

    // ═══════════════════════════════════════════
    // 🔢 Order Limits - حدود الطلب
    // ═══════════════════════════════════════════
    public decimal MinOrderQty { get; set; } = 0.25m;          // الحد الأدنى (ربع كيلو)
    public decimal MaxOrderQty { get; set; } = 50;             // الحد الأقصى

    // ═══════════════════════════════════════════
    // 🚦 Flags - الحالات
    // ═══════════════════════════════════════════
    public bool IsActive { get; set; } = true;                 // متاح للبيع؟
    public bool IsFeatured { get; set; } = false;              // مميز على الصفحة الرئيسية؟

    // ═══════════════════════════════════════════
    // 💵 Tax - الضرائب
    // ═══════════════════════════════════════════
    public bool IsTaxable { get; set; } = true;
    public decimal TaxRate { get; set; } = 0;

    // ═══════════════════════════════════════════
    // 🔗 Relationships - العلاقات
    // ═══════════════════════════════════════════
    public int CategoryId { get; set; }
    public int? BrandId { get; set; }

    // Navigation Properties
    public Category Category { get; set; } = default!;
    public Brand? Brand { get; set; }
    public Unit Unit { get; set; } = default!;
    public Inventory Inventory { get; set; } = default!;

    // ═══════════════════════════════════════════
    // 📅 Audit - التتبع
    // ═══════════════════════════════════════════
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }

    // ═══════════════════════════════════════════
    // 🗑️ Soft Delete
    // ═══════════════════════════════════════════
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
}
```

---

## 💰 شرح نظام التسعير

### 1️⃣ يعني إيه `BaseQuantity`؟

```csharp
public decimal? BaseQuantity { get; set; }   // مثال: 500
public int UnitId { get; set; }              // مثال: gram
```

**الكمية اللي العبوة بتتباع بيها:**

| المنتج | BaseQuantity | Unit |
|--------|--------------|------|
| لبن جهينة | 1 | لتر |
| سكر | 1 | كجم |
| جبنة معلبة | 500 | جرام |
| زيت | 2 | لتر |
| مياه | 12 | عبوة |

> ⚠️ ده وزن **ثابت** للعبوة - مش وزن متغير

---

### 2️⃣ يعني إيه `Price`؟

```csharp
public decimal Price { get; set; }
```

**ده سعر العبوة كاملة - مش سعر الكيلو!**

مثال:

- سكر 1 كجم = 32 جنيه

```
BaseQuantity = 1
Unit = Kg
Price = 32
```

---

### 3️⃣ `ComparePrice` و `CostPrice`

```csharp
public decimal? ComparePrice { get; set; }  // السعر قبل الخصم
public decimal? CostPrice { get; set; }     // سعر الشراء من المورد
```

**مثال: لبن جهينة**

| الحقل | القيمة | المعنى |
|-------|--------|--------|
| CostPrice | 18 جنيه | سعر الشراء من المورد |
| ComparePrice | 25 جنيه | السعر قبل الخصم |
| Price | 22 جنيه | السعر الحالي |

**الفوائد:**

- عرض السعر المشطوب: ~~25 جنيه~~ **22 جنيه** 🔥
- حساب الربح: `22 - 18 = 4 جنيه`

---

## ⚖️ المنتجات بالوزن (الميزان)

### المشكلة

مش كل المنتجات معبأة! في منتجات بتتباع بالوزن:

- 🧀 جبنة
- 🥩 لحمة
- 🍗 فراخ
- 🥬 خضار
- 🍎 فاكهة

### الحل: `IsWeighedProduct`

```csharp
public bool IsWeighedProduct { get; set; }   // هل يباع بالميزان؟
```

---

## 📊 نوعين من المنتجات

| النوع | مثال | التسعير |
|-------|------|---------|
| **منتج معبأ** | لبن – مياه – سكر – زيت | `Price` للعبوة |
| **منتج بالوزن** | جبنة – لحمة – فاكهة | `Price` = سعر الكيلو |

---

## 🧮 إزاي السعر يتحسب؟

### ✅ حالة 1: منتج معبأ

**مثال: جبنة معلبة 500 جم = 110 جنيه**

```csharp
IsWeighedProduct = false
BaseQuantity = 500
Unit = gram
Price = 110
```

**العميل يطلب:**

```
2 عبوة = 2 × 110 = 220 جنيه
```

---

### ✅ حالة 2: منتج بالوزن

**مثال: جبنة رومي - سعر الكيلو = 240 جنيه**

```csharp
IsWeighedProduct = true
BaseQuantity = null          // مفيش عبوة ثابتة
Unit = kg
Price = 240                  // سعر الكيلو
MinOrderQty = 0.25           // الحد الأدنى ربع كيلو
```

**العميل يطلب:**

```
0.5 كجم → السعر = 0.5 × 240 = 120 جنيه
```

**المعادلة:**

```csharp
total = requestedQty * Price;
```

---

## 📦 أمثلة عملية كاملة

### مثال 1: جبنة رومي معلبة 500 جرام

```csharp
new Product
{
    Name = "جبنة رومي 500 جم",
    SKU = "CHEESE-ROMY-500",
    IsWeighedProduct = false,
    BaseQuantity = 500,
    UnitId = 1,              // gram
    Price = 110,
    ComparePrice = 130,
    CostPrice = 95,
    MinOrderQty = 1,
    MaxOrderQty = 10
}
```

---

### مثال 2: سكر 1 كجم

```csharp
new Product
{
    Name = "سكر أبيض 1 كجم",
    SKU = "SUGAR-WHITE-1KG",
    IsWeighedProduct = false,
    BaseQuantity = 1,
    UnitId = 2,              // kg
    Price = 32,
    ComparePrice = null,     // مفيش خصم
    CostPrice = 28,
    MinOrderQty = 1,
    MaxOrderQty = 20
}
```

---

### مثال 3: لحمة بلدي (بالميزان)

```csharp
new Product
{
    Name = "لحمة بلدي",
    SKU = "MEAT-LOCAL",
    IsWeighedProduct = true,
    BaseQuantity = null,     // مفيش عبوة ثابتة
    UnitId = 2,              // kg
    Price = 420,             // سعر الكيلو
    ComparePrice = null,
    CostPrice = 380,
    MinOrderQty = 0.25m,     // ربع كيلو على الأقل
    MaxOrderQty = 10         // 10 كيلو بحد أقصى
}
```

---

### مثال 4: طماطم (بالميزان)

```csharp
new Product
{
    Name = "طماطم طازة",
    SKU = "VEG-TOMATO",
    IsWeighedProduct = true,
    BaseQuantity = null,
    UnitId = 2,              // kg
    Price = 25,              // سعر الكيلو
    MinOrderQty = 0.5m,      // نص كيلو على الأقل
    MaxOrderQty = 20
}
```

---

## 🧱 كلاس Inventory منفصل

```csharp
public class Inventory
{
    public int Id { get; set; }
    public int ProductId { get; set; }

    public int Quantity { get; set; }           // الكمية المتاحة
    public int ReservedQuantity { get; set; }   // الكمية المحجوزة

    public int LowStockThreshold { get; set; } = 10;   // حد التنبيه
    public int ReorderPoint { get; set; } = 20;        // نقطة إعادة الطلب
    public int ReorderQuantity { get; set; } = 50;     // كمية إعادة الطلب

    public DateTime? LastRestocked { get; set; }

    // Navigation
    public Product Product { get; set; } = default!;
}
```

**للمنتجات بالوزن - الـ Inventory بالكيلو:**

```csharp
// لحمة بلدي
Quantity = 120        // عندك 120 كجم
ReservedQuantity = 3.5   // محجوز 3.5 كجم
// المتاح = 120 - 3.5 = 116.5 كجم
```

---

## 📐 كلاس Unit

```csharp
public class Unit
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;     // Kilogram
    public string Symbol { get; set; } = string.Empty;   // kg
    public decimal Multiplier { get; set; }              // 1000 (to base gram)
}
```

**بيانات الـ Units:**

| Id | Name | Symbol | Multiplier |
|----|------|--------|------------|
| 1 | جرام | g | 1 |
| 2 | كيلوجرام | kg | 1000 |
| 3 | مللي لتر | ml | 1 |
| 4 | لتر | L | 1000 |
| 5 | قطعة | pcs | 1 |

---

## 🏷️ في Order Item

```csharp
public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int ProductId { get; set; }

    public string ProductName { get; set; } = string.Empty;  // الاسم وقت الطلب
    public string ProductSKU { get; set; } = string.Empty;

    public decimal Quantity { get; set; }      // ممكن تكون 0.75 كجم
    public decimal UnitPrice { get; set; }     // سعر الوحدة/الكيلو
    public decimal Discount { get; set; }
    public decimal Tax { get; set; }
    public decimal Total { get; set; }

    // Navigation
    public Order Order { get; set; } = default!;
    public Product Product { get; set; } = default!;
}
```

---

## 🔥 ليه النظام ده أفضل؟

| القرار | ليه صح؟ |
|--------|---------|
| فصل Inventory | يمنع اللخبطة ويخلي الستوك transactional |
| فصل Unit | يدعم multi-units |
| SKU | أساس أي سوبرماركت |
| Barcode | كاشير سيستم |
| BaseQuantity | يدعم عبوة 500 جم / 1 كجم |
| Price | مستقل عن الكمية |
| ComparePrice | عروض |
| CostPrice | حساب الربح |
| Min/Max | تحكم في الطلب |
| Tax | دعم الفواتير |
| IsWeighedProduct | دعم البيع بالميزان |

---

## 🏆 النتيجة

كده أنت عامل **Retail System حقيقي** مش مجرد متجر إلكتروني!

وده نفس Design اللي بيتعمل في:

- 🛒 Odoo
- 🏢 SAP
- 🌐 Oracle Retail
- 🛍️ Shopify Plus
- 🏪 Carrefour
- 🏬 Metro
- 🛒 Seoudi
- 🏪 Lulu
- 🛍️ Spinneys

---

## 📊 ملخص التسعير

```
┌─────────────────────────────────────────────────────────────┐
│                    نظام التسعير                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   منتج معبأ (IsWeighedProduct = false)                      │
│   ─────────────────────────────────────                     │
│   BaseQuantity = 500 (جم)                                   │
│   Price = 110 (سعر العبوة)                                  │
│   الطلب: 2 عبوة = 220 جنيه                                  │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   منتج بالوزن (IsWeighedProduct = true)                     │
│   ─────────────────────────────────────                     │
│   BaseQuantity = null                                       │
│   Price = 240 (سعر الكيلو)                                  │
│   الطلب: 0.5 كجم = 120 جنيه                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

*تم الإنشاء: يناير 2026*
