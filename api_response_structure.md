# 📱 API Response Structure للموبايل

## 🎯 القاعدة العامة

كل Response يكون بالشكل ده:

```json
{
  "success": true,
  "message": "تمت العملية بنجاح",
  "data": { ... },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## ✅ Standard Response Wrapper

```csharp
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public string Message { get; set; } = string.Empty;
    public T? Data { get; set; }
    public List<string>? Errors { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}

// للاستخدام
public static class ApiResponse
{
    public static ApiResponse<T> SuccessResponse<T>(T data, string message = "Success")
    {
        return new ApiResponse<T>
        {
            Success = true,
            Message = message,
            Data = data,
            Errors = null
        };
    }

    public static ApiResponse<object> ErrorResponse(string message, List<string>? errors = null)
    {
        return new ApiResponse<object>
        {
            Success = false,
            Message = message,
            Data = null,
            Errors = errors ?? new List<string> { message }
        };
    }

    public static ApiResponse<object> ErrorResponse(List<string> errors)
    {
        return new ApiResponse<object>
        {
            Success = false,
            Message = "حدث خطأ",
            Data = null,
            Errors = errors
        };
    }
}
```

---

## 📦 Product Response

### Single Product

```csharp
public class ProductDto
{
    public int Id { get; set; }
    public string Sku { get; set; } = string.Empty;
    public string? Barcode { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Slug { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public string ImageUrl { get; set; } = string.Empty;
    
    // Pricing
    public decimal Price { get; set; }
    public decimal? ComparePrice { get; set; }  // السعر قبل الخصم
    public decimal? DiscountPercentage => ComparePrice.HasValue 
        ? Math.Round(((ComparePrice.Value - Price) / ComparePrice.Value) * 100, 2) 
        : null;
    
    // Quantity & Unit
    public bool IsWeighedProduct { get; set; }
    public decimal? BaseQuantity { get; set; }
    public string UnitSymbol { get; set; } = string.Empty;  // kg, g, L, ml
    public string UnitName { get; set; } = string.Empty;    // Kilogram, Gram
    
    // Order Limits
    public decimal MinOrderQty { get; set; }
    public decimal MaxOrderQty { get; set; }
    
    // Stock
    public StockStatus StockStatus { get; set; }
    public decimal? AvailableQuantity { get; set; }
    
    // Category & Brand
    public int CategoryId { get; set; }
    public string CategoryName { get; set; } = string.Empty;
    public int? BrandId { get; set; }
    public string? BrandName { get; set; }
    public string? BrandLogoUrl { get; set; }
    
    // Flags
    public bool IsFeatured { get; set; }
    public bool IsNew { get; set; }  // منتج جديد
    
    // For UI
    public string DisplayPrice => IsWeighedProduct 
        ? $"{Price} جنيه / {UnitSymbol}" 
        : $"{Price} جنيه";
    
    public string? StockMessage => StockStatus switch
    {
        StockStatus.InStock => null,
        StockStatus.LowStock => $"متبقي {AvailableQuantity} فقط",
        StockStatus.OutOfStock => "غير متوفر حالياً",
        _ => null
    };
}

public enum StockStatus
{
    InStock,
    LowStock,
    OutOfStock
}
```

**مثال Response:**

```json
{
  "success": true,
  "message": "تم جلب المنتج بنجاح",
  "data": {
    "id": 1,
    "sku": "DAIRY-JUHAY-MILK-1L",
    "barcode": "6221234000015",
    "name": "لبن جهينة كامل الدسم 1 لتر",
    "slug": "juhayna-full-milk-1l",
    "description": "لبن طازج كامل الدسم من جهينة",
    "imageUrl": "https://example.com/products/milk.jpg",
    "price": 25.00,
    "comparePrice": 28.00,
    "discountPercentage": 10.71,
    "isWeighedProduct": false,
    "baseQuantity": 1,
    "unitSymbol": "L",
    "unitName": "لتر",
    "minOrderQty": 1,
    "maxOrderQty": 20,
    "stockStatus": "InStock",
    "availableQuantity": 150,
    "categoryId": 1,
    "categoryName": "ألبان ومنتجات الألبان",
    "brandId": 1,
    "brandName": "جهينة",
    "brandLogoUrl": "https://example.com/brands/juhayna.png",
    "isFeatured": true,
    "isNew": false,
    "displayPrice": "25.00 جنيه",
    "stockMessage": null
  },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

### Product List (Paginated)

```csharp
public class PagedResponse<T>
{
    public List<T> Items { get; set; } = new();
    public int TotalCount { get; set; }
    public int PageNumber { get; set; }
    public int PageSize { get; set; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasPreviousPage => PageNumber > 1;
    public bool HasNextPage => PageNumber < TotalPages;
}
```

**مثال Response:**

```json
{
  "success": true,
  "message": "تم جلب المنتجات بنجاح",
  "data": {
    "items": [
      {
        "id": 1,
        "name": "لبن جهينة",
        "price": 25.00,
        "imageUrl": "...",
        "stockStatus": "InStock"
      },
      {
        "id": 2,
        "name": "جبنة رومي",
        "price": 110.00,
        "comparePrice": 130.00,
        "discountPercentage": 15.38,
        "imageUrl": "...",
        "stockStatus": "LowStock",
        "stockMessage": "متبقي 5 فقط"
      }
    ],
    "totalCount": 245,
    "pageNumber": 1,
    "pageSize": 20,
    "totalPages": 13,
    "hasPreviousPage": false,
    "hasNextPage": true
  },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## 🛒 Cart Response

```csharp
public class CartDto
{
    public int UserId { get; set; }
    public List<CartItemDto> Items { get; set; } = new();
    public CartSummaryDto Summary { get; set; } = new();
}

public class CartItemDto
{
    public int CartId { get; set; }
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public string ProductImage { get; set; } = string.Empty;
    public string Sku { get; set; } = string.Empty;
    
    // Pricing
    public decimal UnitPrice { get; set; }
    public decimal? ComparePrice { get; set; }
    
    // Quantity
    public decimal Quantity { get; set; }
    public bool IsWeighedProduct { get; set; }
    public string UnitSymbol { get; set; } = string.Empty;
    
    // Calculated
    public decimal TotalPrice => UnitPrice * Quantity;
    public decimal? SavedAmount => ComparePrice.HasValue 
        ? (ComparePrice.Value - UnitPrice) * Quantity 
        : null;
    
    // Stock
    public bool InStock { get; set; }
    public decimal? AvailableQuantity { get; set; }
    public string? StockWarning { get; set; }
}

public class CartSummaryDto
{
    public decimal Subtotal { get; set; }
    public decimal DeliveryFee { get; set; }
    public decimal Discount { get; set; }
    public decimal Tax { get; set; }
    public decimal Total { get; set; }
    public int ItemsCount { get; set; }
    public decimal? TotalSavings { get; set; }
}
```

**مثال Response:**

```json
{
  "success": true,
  "message": "تم جلب السلة بنجاح",
  "data": {
    "userId": 123,
    "items": [
      {
        "cartId": 1,
        "productId": 1,
        "productName": "لبن جهينة 1 لتر",
        "productImage": "https://example.com/milk.jpg",
        "sku": "DAIRY-JUHAY-MILK-1L",
        "unitPrice": 25.00,
        "comparePrice": 28.00,
        "quantity": 2,
        "isWeighedProduct": false,
        "unitSymbol": "عبوة",
        "totalPrice": 50.00,
        "savedAmount": 6.00,
        "inStock": true,
        "availableQuantity": 150,
        "stockWarning": null
      },
      {
        "cartId": 2,
        "productId": 5,
        "productName": "لحمة بلدي",
        "productImage": "https://example.com/meat.jpg",
        "sku": "MEAT-LOCAL",
        "unitPrice": 420.00,
        "comparePrice": null,
        "quantity": 0.5,
        "isWeighedProduct": true,
        "unitSymbol": "كجم",
        "totalPrice": 210.00,
        "savedAmount": null,
        "inStock": true,
        "availableQuantity": 25,
        "stockWarning": null
      }
    ],
    "summary": {
      "subtotal": 260.00,
      "deliveryFee": 20.00,
      "discount": 0,
      "tax": 0,
      "total": 280.00,
      "itemsCount": 2,
      "totalSavings": 6.00
    }
  },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## 📝 Order Response

```csharp
public class OrderDto
{
    public int OrderId { get; set; }
    public string OrderNumber { get; set; } = string.Empty;
    public OrderStatus Status { get; set; }
    public string StatusText => Status switch
    {
        OrderStatus.Pending => "قيد الانتظار",
        OrderStatus.Confirmed => "تم التأكيد",
        OrderStatus.Processing => "جاري التجهيز",
        OrderStatus.Packed => "تم التعبئة",
        OrderStatus.OutForDelivery => "في الطريق إليك",
        OrderStatus.Delivered => "تم التوصيل",
        OrderStatus.Cancelled => "ملغي",
        OrderStatus.Refunded => "تم الاسترجاع",
        _ => "غير معروف"
    };
    
    // Items
    public List<OrderItemDto> Items { get; set; } = new();
    
    // Pricing
    public decimal Subtotal { get; set; }
    public decimal DeliveryFee { get; set; }
    public decimal Tax { get; set; }
    public decimal Discount { get; set; }
    public decimal Total { get; set; }
    
    // Delivery
    public AddressDto DeliveryAddress { get; set; } = new();
    public DateTime? DeliveryDate { get; set; }
    public string? DeliverySlot { get; set; }
    
    // Payment
    public PaymentMethod PaymentMethod { get; set; }
    public string PaymentMethodText => PaymentMethod switch
    {
        PaymentMethod.COD => "الدفع عند الاستلام",
        PaymentMethod.Card => "بطاقة ائتمان",
        PaymentMethod.Wallet => "محفظة إلكترونية",
        _ => "غير محدد"
    };
    public PaymentStatus PaymentStatus { get; set; }
    
    // Dates
    public DateTime CreatedAt { get; set; }
    public DateTime? DeliveredAt { get; set; }
    
    // Tracking
    public List<OrderStatusHistoryDto> StatusHistory { get; set; } = new();
    
    // Notes
    public string? CustomerNotes { get; set; }
}

public class OrderItemDto
{
    public int OrderItemId { get; set; }
    public int ProductId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public string ProductImage { get; set; } = string.Empty;
    public string Sku { get; set; } = string.Empty;
    
    public decimal RequestedQuantity { get; set; }
    public decimal? ActualQuantity { get; set; }  // للمنتجات بالوزن
    
    public decimal UnitPrice { get; set; }
    public decimal EstimatedTotal { get; set; }
    public decimal? ActualTotal { get; set; }
    
    public string UnitSymbol { get; set; } = string.Empty;
    public bool IsWeighedProduct { get; set; }
    
    public string? WeightNote => IsWeighedProduct && ActualQuantity.HasValue
        ? $"الوزن الفعلي: {ActualQuantity} {UnitSymbol}"
        : null;
}

public class AddressDto
{
    public int AddressId { get; set; }
    public string Label { get; set; } = string.Empty;  // Home, Office
    public string AddressLine1 { get; set; } = string.Empty;
    public string? AddressLine2 { get; set; }
    public string City { get; set; } = string.Empty;
    public string State { get; set; } = string.Empty;
    public string PostalCode { get; set; } = string.Empty;
    public string FullAddress => $"{AddressLine1}, {City}, {State} {PostalCode}";
}

public class OrderStatusHistoryDto
{
    public OrderStatus Status { get; set; }
    public string StatusText { get; set; } = string.Empty;
    public DateTime Timestamp { get; set; }
    public string? Note { get; set; }
}

public enum OrderStatus
{
    Pending,
    Confirmed,
    Processing,
    Packed,
    OutForDelivery,
    Delivered,
    Cancelled,
    Refunded
}

public enum PaymentMethod
{
    COD,
    Card,
    Wallet
}

public enum PaymentStatus
{
    Pending,
    Paid,
    Failed,
    Refunded
}
```

**مثال Response:**

```json
{
  "success": true,
  "message": "تم جلب الطلب بنجاح",
  "data": {
    "orderId": 1234,
    "orderNumber": "ORD-20260113-0001",
    "status": "OutForDelivery",
    "statusText": "في الطريق إليك",
    "items": [
      {
        "orderItemId": 1,
        "productId": 1,
        "productName": "لبن جهينة 1 لتر",
        "productImage": "...",
        "sku": "DAIRY-JUHAY-MILK-1L",
        "requestedQuantity": 2,
        "actualQuantity": null,
        "unitPrice": 25.00,
        "estimatedTotal": 50.00,
        "actualTotal": null,
        "unitSymbol": "عبوة",
        "isWeighedProduct": false,
        "weightNote": null
      },
      {
        "orderItemId": 2,
        "productId": 5,
        "productName": "لحمة بلدي",
        "productImage": "...",
        "sku": "MEAT-LOCAL",
        "requestedQuantity": 0.5,
        "actualQuantity": 0.487,
        "unitPrice": 420.00,
        "estimatedTotal": 210.00,
        "actualTotal": 204.54,
        "unitSymbol": "كجم",
        "isWeighedProduct": true,
        "weightNote": "الوزن الفعلي: 0.487 كجم"
      }
    ],
    "subtotal": 254.54,
    "deliveryFee": 20.00,
    "tax": 0,
    "discount": 0,
    "total": 274.54,
    "deliveryAddress": {
      "addressId": 1,
      "label": "المنزل",
      "addressLine1": "15 شارع الجامعة",
      "addressLine2": "الدور الثالث",
      "city": "القاهرة",
      "state": "القاهرة",
      "postalCode": "11511",
      "fullAddress": "15 شارع الجامعة, القاهرة, القاهرة 11511"
    },
    "deliveryDate": "2026-01-14",
    "deliverySlot": "12:00 - 15:00",
    "paymentMethod": "COD",
    "paymentMethodText": "الدفع عند الاستلام",
    "paymentStatus": "Pending",
    "createdAt": "2026-01-13T10:30:00Z",
    "deliveredAt": null,
    "statusHistory": [
      {
        "status": "Pending",
        "statusText": "قيد الانتظار",
        "timestamp": "2026-01-13T10:30:00Z",
        "note": "تم استلام الطلب"
      },
      {
        "status": "Confirmed",
        "statusText": "تم التأكيد",
        "timestamp": "2026-01-13T10:35:00Z",
        "note": null
      },
      {
        "status": "Processing",
        "statusText": "جاري التجهيز",
        "timestamp": "2026-01-13T11:00:00Z",
        "note": null
      },
      {
        "status": "OutForDelivery",
        "statusText": "في الطريق إليك",
        "timestamp": "2026-01-13T14:20:00Z",
        "note": "المندوب: أحمد محمد - 01234567890"
      }
    ],
    "customerNotes": "من فضلك اتصل قبل الوصول"
  },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## 🏷️ Category Response

```csharp
public class CategoryDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Slug { get; set; } = string.Empty;
    public string? Description { get; set; }
    public string? ImageUrl { get; set; }
    public string? Icon { get; set; }
    
    public int? ParentId { get; set; }
    public List<CategoryDto>? Subcategories { get; set; }
    
    public int ProductsCount { get; set; }
}
```

**مثال Response (Categories List):**

```json
{
  "success": true,
  "message": "تم جلب الفئات بنجاح",
  "data": [
    {
      "id": 1,
      "name": "ألبان ومنتجات الألبان",
      "slug": "dairy-products",
      "description": "حليب وجبن وزبادي",
      "imageUrl": "https://example.com/categories/dairy.jpg",
      "icon": "🥛",
      "parentId": null,
      "subcategories": [
        {
          "id": 11,
          "name": "حليب",
          "slug": "milk",
          "parentId": 1,
          "productsCount": 25
        },
        {
          "id": 12,
          "name": "جبن",
          "slug": "cheese",
          "parentId": 1,
          "productsCount": 42
        }
      ],
      "productsCount": 120
    },
    {
      "id": 2,
      "name": "مشروبات",
      "slug": "beverages",
      "imageUrl": "...",
      "icon": "🥤",
      "parentId": null,
      "productsCount": 85
    }
  ],
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## ❌ Error Responses

### 1. Not Found (404)

```json
{
  "success": false,
  "message": "المنتج غير موجود",
  "data": null,
  "errors": [
    "Product with ID 999 not found"
  ],
  "timestamp": "2026-01-13T14:30:00Z"
}
```

### 2. Validation Error (400)

```json
{
  "success": false,
  "message": "بيانات غير صحيحة",
  "data": null,
  "errors": [
    "Name: الاسم مطلوب",
    "Price: السعر يجب أن يكون أكبر من صفر",
    "CategoryId: الفئة غير موجودة"
  ],
  "timestamp": "2026-01-13T14:30:00Z"
}
```

### 3. Out of Stock

```json
{
  "success": false,
  "message": "المنتج غير متوفر",
  "data": {
    "productId": 123,
    "productName": "لبن جهينة",
    "requestedQuantity": 5,
    "availableQuantity": 0
  },
  "errors": [
    "المنتج غير متوفر في المخزون حالياً"
  ],
  "timestamp": "2026-01-13T14:30:00Z"
}
```

### 4. Insufficient Stock

```json
{
  "success": false,
  "message": "الكمية المطلوبة غير متوفرة",
  "data": {
    "productId": 123,
    "productName": "جبنة رومي",
    "requestedQuantity": 10,
    "availableQuantity": 3
  },
  "errors": [
    "الكمية المتاحة: 3 فقط"
  ],
  "timestamp": "2026-01-13T14:30:00Z"
}
```

### 5. Unauthorized (401)

```json
{
  "success": false,
  "message": "غير مصرح",
  "data": null,
  "errors": [
    "يجب تسجيل الدخول أولاً"
  ],
  "timestamp": "2026-01-13T14:30:00Z"
}
```

### 6. Server Error (500)

```json
{
  "success": false,
  "message": "حدث خطأ في الخادم",
  "data": null,
  "errors": [
    "An unexpected error occurred. Please try again later."
  ],
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## 🔐 Authentication Response

### Login Success

```json
{
  "success": true,
  "message": "تم تسجيل الدخول بنجاح",
  "data": {
    "user": {
      "id": 123,
      "email": "user@example.com",
      "firstName": "محمد",
      "lastName": "أحمد",
      "phone": "01234567890",
      "role": "customer"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "a1b2c3d4e5f6...",
    "expiresIn": 3600
  },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## 📊 Search Response

```csharp
public class SearchResultDto
{
    public string Query { get; set; } = string.Empty;
    public List<ProductDto> Products { get; set; } = new();
    public List<CategoryDto> Categories { get; set; } = new();
    public int TotalResults { get; set; }
}
```

```json
{
  "success": true,
  "message": "نتائج البحث",
  "data": {
    "query": "لبن",
    "products": [
      {
        "id": 1,
        "name": "لبن جهينة",
        "price": 25.00,
        "imageUrl": "..."
      }
    ],
    "categories": [
      {
        "id": 1,
        "name": "ألبان ومنتجات الألبان"
      }
    ],
    "totalResults": 15
  },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## 🎯 Success Messages (Add/Update/Delete)

### Add to Cart

```json
{
  "success": true,
  "message": "تمت إضافة المنتج إلى السلة",
  "data": {
    "cartItemsCount": 3,
    "cartTotal": 280.00
  },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

### Place Order

```json
{
  "success": true,
  "message": "تم تقديم الطلب بنجاح",
  "data": {
    "orderId": 1234,
    "orderNumber": "ORD-20260113-0001",
    "total": 274.54,
    "estimatedDelivery": "2026-01-14T15:00:00Z"
  },
  "errors": null,
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

## 🛠️ Controller Example

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;

    [HttpGet("{id}")]
    public async Task<ActionResult<ApiResponse<ProductDto>>> GetProduct(int id)
    {
        try
        {
            var product = await _productService.GetByIdAsync(id);
            
            if (product == null)
            {
                return NotFound(ApiResponse.ErrorResponse(
                    "المنتج غير موجود",
                    new List<string> { $"Product with ID {id} not found" }
                ));
            }
            
            return Ok(ApiResponse.SuccessResponse(product, "تم جلب المنتج بنجاح"));
        }
        catch (Exception ex)
        {
            return StatusCode(500, ApiResponse.ErrorResponse(
                "حدث خطأ في الخادم",
                new List<string> { ex.Message }
            ));
        }
    }

    [HttpGet]
    public async Task<ActionResult<ApiResponse<PagedResponse<ProductDto>>>> GetProducts(
        [FromQuery] int pageNumber = 1,
        [FromQuery] int pageSize = 20,
        [FromQuery] int? categoryId = null)
    {
        var products = await _productService.GetPagedAsync(pageNumber, pageSize, categoryId);
        return Ok(ApiResponse.SuccessResponse(products, "تم جلب المنتجات بنجاح"));
    }

    [HttpPost("cart")]
    [Authorize]
    public async Task<ActionResult<ApiResponse<object>>> AddToCart([FromBody] AddToCartDto dto)
    {
        if (!ModelState.IsValid)
        {
            var errors = ModelState.Values
                .SelectMany(v => v.Errors)
                .Select(e => e.ErrorMessage)
                .ToList();
            return BadRequest(ApiResponse.ErrorResponse(errors));
        }

        var result = await _cartService.AddToCartAsync(dto);
        
        if (!result.Success)
        {
            return BadRequest(ApiResponse.ErrorResponse(result.Message, result.Errors));
        }

        return Ok(ApiResponse.SuccessResponse(result.Data, "تمت إضافة المنتج إلى السلة"));
    }
}
```

---

## 📱 ملخص للموبايل Developer

| Endpoint | Response Type |
|----------|--------------|
| `GET /api/products` | `PagedResponse<ProductDto>` |
| `GET /api/products/{id}` | `ProductDto` |
| `GET /api/categories` | `List<CategoryDto>` |
| `GET /api/cart` | `CartDto` |
| `POST /api/cart` | Success message + cart count |
| `GET /api/orders` | `PagedResponse<OrderDto>` |
| `GET /api/orders/{id}` | `OrderDto` |
| `POST /api/orders` | Order created response |

### HTTP Status Codes

- `200` - Success
- `201` - Created
- `400` - Bad Request (validation errors)
- `401` - Unauthorized
- `404` - Not Found
- `500` - Server Error

### كل Response فيه

```json
{
  "success": true/false,
  "message": "رسالة للعرض",
  "data": { ... },
  "errors": ["..."],
  "timestamp": "2026-01-13T14:30:00Z"
}
```

---

*تم الإنشاء: يناير 2026*
