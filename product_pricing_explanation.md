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

## 🔖 Auto-Generate SKU & Barcode

### ما هو SKU؟

**SKU = Stock Keeping Unit** - كود داخلي فريد لكل منتج تستخدمه أنت.

```
SKU: DAIRY-CHEESE-ROMY-500G
     ────── ────── ──── ────
       │      │     │    │
       
   Category Brand  Name Size
```

### ما هو Barcode؟

**Barcode** - كود عالمي للمنتجات (EAN-13 أو UPC).

```
Barcode: 6221234567890
         ─── ───────── ─
          │      │      │
      Country Company Check
```

---

## 🎯 طرق توليد SKU تلقائياً

### الطريقة 1: Pattern-Based (الأكثر شيوعاً)

```csharp
public class SkuGenerator
{
    public string GenerateSku(Product product, Category category, Brand? brand)
    {
        // Format: CAT-BRAND-NAME-SIZE
        // Example: DAIRY-JUHAYNA-MILK-1L
        
        var categoryCode = GetCategoryCode(category.Name);      // DAIRY
        var brandCode = brand != null ? GetBrandCode(brand.Name) : "GEN";  // JUHAYNA
        var nameCode = GetNameCode(product.Name);               // MILK
        var sizeCode = GetSizeCode(product.BaseQuantity, product.Unit);  // 1L
        
        return $"{categoryCode}-{brandCode}-{nameCode}-{sizeCode}".ToUpper();
    }
    
    private string GetCategoryCode(string name)
    {
        // أول 5 حروف أو اختصار محدد
        var codes = new Dictionary<string, string>
        {
            ["Dairy & Eggs"] = "DAIRY",
            ["Beverages"] = "BEV",
            ["Groceries"] = "GROC",
            ["Frozen Foods"] = "FRZN",
            ["Snacks"] = "SNACK",
            ["Personal Care"] = "CARE",
            ["Household"] = "HOME"
        };
        
        return codes.GetValueOrDefault(name, name[..Math.Min(5, name.Length)]);
    }
    
    private string GetBrandCode(string name)
    {
        // أول 3-6 حروف
        return name.Replace(" ", "")[..Math.Min(6, name.Length)];
    }
    
    private string GetNameCode(string name)
    {
        // إزالة الكلمات الشائعة والمسافات
        var words = name.Split(' ')
            .Where(w => w.Length > 2)
            .Take(2);
        return string.Join("", words)[..Math.Min(8, string.Join("", words).Length)];
    }
    
    private string GetSizeCode(decimal? quantity, Unit unit)
    {
        if (quantity == null) return "WGT";  // للمنتجات بالوزن
        
        return unit.Symbol switch
        {
            "g" when quantity >= 1000 => $"{quantity / 1000}KG",
            "g" => $"{quantity}G",
            "ml" when quantity >= 1000 => $"{quantity / 1000}L",
            "ml" => $"{quantity}ML",
            "kg" => $"{quantity}KG",
            "L" => $"{quantity}L",
            "pcs" => $"{quantity}PC",
            _ => quantity.ToString()
        };
    }
}
```

**أمثلة:**

| المنتج | Category | Brand | الـ SKU |
|--------|----------|-------|---------|
| لبن جهينة 1 لتر | Dairy | Juhayna | `DAIRY-JUHAY-MILK-1L` |
| جبنة رومي 500 جم | Dairy | President | `DAIRY-PRESID-ROMY-500G` |
| مياه نستله 1.5 لتر | Beverages | Nestle | `BEV-NESTLE-WATER-1.5L` |
| لحمة بلدي (بالوزن) | Meat | - | `MEAT-GEN-LOCALBEEF-WGT` |

---

### الطريقة 2: Sequential with Prefix

```csharp
public class SequentialSkuGenerator
{
    private readonly AppDbContext _context;
    
    public async Task<string> GenerateSkuAsync(int categoryId)
    {
        // Format: CAT001-00001
        // Example: DAI-00542
        
        var categoryCode = await GetCategoryCodeAsync(categoryId);
        var lastSku = await _context.Products
            .Where(p => p.SKU.StartsWith(categoryCode))
            .OrderByDescending(p => p.SKU)
            .Select(p => p.SKU)
            .FirstOrDefaultAsync();
        
        int nextNumber = 1;
        if (lastSku != null)
        {
            var numberPart = lastSku.Split('-').Last();
            nextNumber = int.Parse(numberPart) + 1;
        }
        
        return $"{categoryCode}-{nextNumber:D5}";
    }
    
    private async Task<string> GetCategoryCodeAsync(int categoryId)
    {
        var category = await _context.Categories.FindAsync(categoryId);
        return category?.Name[..3].ToUpper() ?? "GEN";
    }
}

// الاستخدام:
// DAI-00001 (أول منتج ألبان)
// DAI-00002 (تاني منتج ألبان)
// BEV-00001 (أول منتج مشروبات)
```

---

### الطريقة 3: Timestamp-Based

```csharp
public class TimestampSkuGenerator
{
    public string GenerateSku(string categoryCode)
    {
        // Format: CAT-YYMMDD-HHMMSS
        // Example: DAI-260113-143052
        
        var timestamp = DateTime.Now.ToString("yyMMdd-HHmmss");
        return $"{categoryCode}-{timestamp}";
    }
}
```

---

## 📊 توليد Barcode تلقائياً

### نوع 1: EAN-13 (الأكثر استخداماً)

```
┌─────────────────────────────────────────┐
│           EAN-13 Structure               │
├─────────────────────────────────────────┤
│  6  2  2  1  2  3  4  5  6  7  8  9  0  │
│  ─────  ─────────────────────────  ─    │
│    │           │                   │    │
│ Country    Product Code      Check Digit│
│  (622=     (assigned by        (calculated)
│   Egypt)    your company)              │
└─────────────────────────────────────────┘
```

### الكود

```csharp
public class BarcodeGenerator
{
    private readonly string _countryCode = "622";  // Egypt
    private readonly string _companyCode = "1234"; // Your company code (4-7 digits)
    
    public string GenerateEAN13(int productSequence)
    {
        // Format: CCCMMMMPPPPPC
        // C = Country (3), M = Manufacturer (4), P = Product (5), C = Check (1)
        
        var productCode = productSequence.ToString("D5");
        var partialBarcode = $"{_countryCode}{_companyCode}{productCode}";
        
        var checkDigit = CalculateCheckDigit(partialBarcode);
        
        return partialBarcode + checkDigit;
    }
    
    private int CalculateCheckDigit(string barcode)
    {
        // EAN-13 Check Digit Algorithm
        int sum = 0;
        for (int i = 0; i < 12; i++)
        {
            int digit = int.Parse(barcode[i].ToString());
            sum += (i % 2 == 0) ? digit : digit * 3;
        }
        
        int checkDigit = (10 - (sum % 10)) % 10;
        return checkDigit;
    }
}

// الاستخدام:
var generator = new BarcodeGenerator();
var barcode = generator.GenerateEAN13(1);     // 6221234000015
var barcode2 = generator.GenerateEAN13(542);  // 6221234005427
```

---

### نوع 2: Internal Barcode (للمنتجات بالوزن)

```csharp
public class WeightBarcodeGenerator
{
    // Format: 2PPPPPWWWWWC
    // 2 = Internal prefix
    // P = Product code (5 digits)
    // W = Weight in grams (5 digits)
    // C = Check digit
    
    public string GenerateWeightBarcode(int productCode, decimal weightKg)
    {
        var prefix = "2";
        var product = productCode.ToString("D5");
        var weight = ((int)(weightKg * 1000)).ToString("D5");  // Convert to grams
        
        var partialBarcode = $"{prefix}{product}{weight}";
        var checkDigit = CalculateCheckDigit(partialBarcode);
        
        return partialBarcode + checkDigit;
    }
    
    // مثال: منتج رقم 123، وزن 0.487 كجم
    // Barcode: 200123004870
    //          2 00123 00487 0
    //          │   │     │   │
    //       Internal Product Weight Check
}
```

---

## 🛠️ Service كامل للـ SKU & Barcode

```csharp
public interface IProductCodeService
{
    Task<string> GenerateSkuAsync(Product product);
    Task<string> GenerateBarcodeAsync(int productSequence);
    string GenerateWeightBarcode(int productCode, decimal weightKg);
    Task<bool> IsSkuUniqueAsync(string sku);
    Task<bool> IsBarcodeUniqueAsync(string barcode);
}

public class ProductCodeService : IProductCodeService
{
    private readonly AppDbContext _context;
    private readonly string _countryCode = "622";
    private readonly string _companyCode = "1234";
    
    public ProductCodeService(AppDbContext context)
    {
        _context = context;
    }
    
    public async Task<string> GenerateSkuAsync(Product product)
    {
        var category = await _context.Categories.FindAsync(product.CategoryId);
        var brand = product.BrandId.HasValue 
            ? await _context.Brands.FindAsync(product.BrandId) 
            : null;
        
        string baseSku;
        int attempt = 0;
        
        do
        {
            baseSku = BuildSku(product, category!, brand, attempt);
            attempt++;
        } 
        while (await _context.Products.AnyAsync(p => p.SKU == baseSku));
        
        return baseSku;
    }
    
    private string BuildSku(Product product, Category category, Brand? brand, int attempt)
    {
        var catCode = category.Name[..Math.Min(3, category.Name.Length)].ToUpper();
        var brandCode = brand?.Name[..Math.Min(4, brand.Name.Length)].ToUpper() ?? "GEN";
        var nameCode = new string(product.Name
            .Where(c => char.IsLetter(c))
            .Take(6)
            .ToArray()).ToUpper();
        
        var suffix = attempt > 0 ? $"-{attempt}" : "";
        
        return $"{catCode}-{brandCode}-{nameCode}{suffix}";
    }
    
    public async Task<string> GenerateBarcodeAsync(int productSequence)
    {
        string barcode;
        do
        {
            var productCode = productSequence.ToString("D5");
            var partialBarcode = $"{_countryCode}{_companyCode}{productCode}";
            var checkDigit = CalculateEAN13CheckDigit(partialBarcode);
            barcode = partialBarcode + checkDigit;
            productSequence++;
        }
        while (await _context.Products.AnyAsync(p => p.Barcode == barcode));
        
        return barcode;
    }
    
    public string GenerateWeightBarcode(int productCode, decimal weightKg)
    {
        var prefix = "2";
        var product = productCode.ToString("D5");
        var weight = ((int)(weightKg * 1000)).ToString("D5");
        var partial = $"{prefix}{product}{weight}";
        var check = CalculateEAN13CheckDigit(partial);
        return partial + check;
    }
    
    public async Task<bool> IsSkuUniqueAsync(string sku)
        => !await _context.Products.AnyAsync(p => p.SKU == sku);
    
    public async Task<bool> IsBarcodeUniqueAsync(string barcode)
        => !await _context.Products.AnyAsync(p => p.Barcode == barcode);
    
    private int CalculateEAN13CheckDigit(string barcode)
    {
        int sum = 0;
        for (int i = 0; i < 12; i++)
        {
            int digit = int.Parse(barcode[i].ToString());
            sum += (i % 2 == 0) ? digit : digit * 3;
        }
        return (10 - (sum % 10)) % 10;
    }
}
```

---

## 🎯 استخدام في Product Service

```csharp
public class ProductService
{
    private readonly AppDbContext _context;
    private readonly IProductCodeService _codeService;
    
    public async Task<Product> CreateProductAsync(CreateProductDto dto)
    {
        var product = new Product
        {
            Name = dto.Name,
            CategoryId = dto.CategoryId,
            BrandId = dto.BrandId,
            Price = dto.Price,
            // ... other properties
        };
        
        // Auto-generate SKU if not provided
        if (string.IsNullOrEmpty(dto.SKU))
        {
            product.SKU = await _codeService.GenerateSkuAsync(product);
        }
        else
        {
            product.SKU = dto.SKU;
        }
        
        // Auto-generate Barcode if not provided
        if (string.IsNullOrEmpty(dto.Barcode))
        {
            var sequence = await _context.Products.CountAsync() + 1;
            product.Barcode = await _codeService.GenerateBarcodeAsync(sequence);
        }
        else
        {
            product.Barcode = dto.Barcode;
        }
        
        // Generate Slug
        product.Slug = GenerateSlug(product.Name);
        
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        
        return product;
    }
    
    private string GenerateSlug(string name)
    {
        return name
            .ToLower()
            .Replace(" ", "-")
            .Replace("--", "-");
    }
}
```

---

## 📊 ملخص

| الكود | الطريقة | المثال |
|-------|---------|--------|
| **SKU** | Category + Brand + Name + Size | `DAIRY-JUHAY-MILK-1L` |
| **Barcode** | Country + Company + Product + Check | `6221234000015` |
| **Weight Barcode** | 2 + Product + Weight + Check | `200123004870` |
| **Slug** | Name to URL | `fresh-milk-1-liter` |

---

*تم الإنشاء: يناير 2026*
