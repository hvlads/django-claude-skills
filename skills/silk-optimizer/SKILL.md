---
name: silk-optimizer
description: Automatically detects and fixes N+1 queries, missing indexes, and performance issues using Django Silk profiling
args: <route_path_or_silk_request_id>
examples:
  - /silk-optimizer /api/orders/123/items
  - /silk-optimizer fa28f8d5-3ef7-4f8d-b091-fd16b3dd76f0
---

# Silk Optimizer - Django N+1 Query Detection & Fix

Analyzes API endpoint performance using Django Silk profiling data and automatically fixes:
- N+1 query problems
- Duplicate queries
- Missing database indexes
- Inefficient serializers

## Input Options

**Option 1: Route Path** - Analyzes last request to this route
```bash
/silk-optimizer /api/orders/123/items
```

**Option 2: Silk Request ID** - Analyzes specific request from Silk dashboard
```bash
/silk-optimizer fa28f8d5-3ef7-4f8d-b091-fd16b3dd76f0
```

User makes the request manually (browser/Postman/curl with auth), then skill analyzes Silk logs.

## Workflow

1. **User makes request**: Execute route manually with auth in browser/Postman
2. **Fetch Silk data**: Query Silk database for the latest request
3. **Analyze problems**:
   - Detect duplicate queries (N+1)
   - Find slow queries (> 100ms)
   - Check for missing `select_related`/`prefetch_related`
   - Identify queries that need indexes
4. **Locate source code**: Find viewset/serializer responsible for the queries
5. **Generate fixes**:
   - Add `select_related()` for ForeignKey
   - Add `prefetch_related()` for ManyToMany/Reverse FK
   - Add `only()` for unused fields
   - Create migration with indexes
   - Optimize serializers (annotate, remove SerializerMethodField)
6. **Show diff**: Display proposed changes
7. **Confirm**: Ask user for approval
8. **Apply changes**: Edit files and create migration if needed

## Instructions

When this skill is invoked:

### Step 1: Determine Input Type

Check if argument is:
- UUID format → Silk request ID
- Path format → Route path

### Step 2: Query Silk Data

Use MCP PostgreSQL tool to fetch profiling data:

```sql
-- If route path provided, get latest request
SELECT 
    r.id,
    r.path,
    r.query_params,
    r.time_taken,
    r.num_sql_queries,
    r.start_time
FROM silk_request r
WHERE r.path = '{{route_path}}'
ORDER BY r.start_time DESC
LIMIT 1;

-- Get all SQL queries for the request
SELECT 
    q.id,
    q.query,
    q.start_time,
    q.end_time,
    q.traceback
FROM silk_sqlquery q
WHERE q.request_id = '{{request_id}}'
ORDER BY q.start_time;
```

### Step 3: Analyze Problems

**Detect N+1 Queries:**
- Find queries that repeat with only parameter changes
- Group by query pattern (replace literals with placeholders)
- If same query pattern appears > 3 times → N+1 detected

**Detect Slow Queries:**
- Queries with duration > 100ms
- Check if index would help

**Detect Missing Optimizations:**
- SELECT * without explicit fields → add `only()`
- JOIN missing in queries → add `select_related()`
- Subqueries for related objects → add `prefetch_related()`

### Step 4: Locate Source Code

From Silk traceback, extract:
- Viewset class and file path
- Serializer class and file path
- QuerySet location

Use Grep to find the relevant code:
```python
# Find viewset
Grep(pattern="class {{ViewSetName}}")

# Find serializer
Grep(pattern="class {{SerializerName}}")
```

### Step 5: Generate Fixes

**For N+1 on ForeignKey:**
```python
# Before
queryset = Order.objects.all()

# After
queryset = Order.objects.select_related('customer', 'shipping_address')
```

**For N+1 on Reverse FK/M2M:**
```python
# Before
queryset = Order.objects.all()

# After  
queryset = Order.objects.prefetch_related('items', 'payments')
```

**For Missing Fields Filter:**
```python
# Before
queryset = Product.objects.all()

# After
queryset = Product.objects.only('id', 'name', 'price', 'stock')
```

**For Missing Index:**
```python
# Add index directly to model (recommended)
class Order(models.Model):
    status = models.CharField(max_length=20)
    created_at = models.DateTimeField(auto_now_add=True)
    # ... other fields
    
    class Meta:
        indexes = [
            models.Index(fields=['status', 'created_at'], name='order_status_created_idx'),
        ]

# Then create migration
python manage.py makemigrations
```

**For Serializer Optimization:**
```python
# Before: N+1 in SerializerMethodField
class OrderSerializer(serializers.ModelSerializer):
    customer_name = serializers.SerializerMethodField()
    
    def get_customer_name(self, obj):
        return obj.customer.name  # N+1!

# After Option 1: Use source (simple case)
class OrderSerializer(serializers.ModelSerializer):
    customer_name = serializers.CharField(source='customer.name', read_only=True)

# After Option 2: Use annotate (complex case)
# In viewset:
queryset = Order.objects.annotate(
    _customer_name=F('customer__name')
)

# In serializer:
def get_customer_name(self, obj):
    return getattr(obj, '_customer_name', None)

# Remember to add select_related in viewset
```

### Step 6: Show Diff and Confirm

Display all proposed changes using markdown code blocks with file paths.

Example output:
```markdown
## Analysis Results

**Route**: /api/orders/123/items
**Total queries**: 156
**Time taken**: 2.3s

### Problems Found:

1. **N+1 Query**: OrderItem querying Product - 142 queries
   - Pattern: `SELECT * FROM products WHERE id = ?`
   - Repeated 142 times
   - Fix: Add `select_related('product')` in OrderItemViewSet

2. **Slow Query**: Customer lookup (450ms)
   - Query: `SELECT * FROM customers WHERE id = 123`
   - Missing index on `email` field
   - Fix: Create index migration

3. **Unused Fields**: Loading all Product fields but only using 5
   - Currently: SELECT * FROM products
   - Fix: Add `only('id', 'name', 'price', 'sku', 'stock')`

### Proposed Changes:

**File**: `api/orders/views.py:45`
\```diff
- queryset = OrderItem.objects.filter(order=order)
+ queryset = OrderItem.objects.filter(order=order).select_related(
+     'product',
+     'product__category',
+     'order__customer'
+ )
\```

**File**: `api/orders/serializers.py:28`
\```diff
class ProductSerializer(serializers.ModelSerializer):
-   category_name = serializers.SerializerMethodField()
+   category_name = serializers.CharField(source='category.name', read_only=True)
    
-   def get_category_name(self, obj):
-       return obj.category.name
\```

**File**: `shop/migrations/0042_add_customer_indexes.py`
\```python
# New migration
operations = [
    migrations.AddIndex(
        model_name='customer',
        index=models.Index(fields=['email'], name='customer_email_idx'),
    ),
]
\```

**Expected Improvement**: 156 queries → ~10 queries, 2.3s → ~150ms

Apply these changes? (yes/no)
```

### Step 7: Apply Changes

If user confirms:
1. Use Edit tool to modify code files
2. Use Write tool to create migration file if needed
3. Suggest running `python manage.py migrate` and retesting
4. Suggest re-running the route to verify improvement

If user declines, ask which changes to apply selectively.

## Important Notes

- **Test after changes**: Always suggest re-running the route to verify improvement
- **Don't auto-commit**: Only edit files, let user review and commit
- **Handle auth**: If route requires authentication, mention this
- **Multiple fixes**: Prioritize by impact (fix highest query count first)
- **Preserve logic**: Don't change business logic, only optimize queries
- **Annotate vs Source**: Use `source=` for simple cases, `annotate()` for complex/nested fields

## Error Handling

- If Silk has no data for route → ask user to execute route first manually
- If can't find source code → ask user to provide file path
- If fix is complex → explain options and ask user to choose
- If migration conflicts → check existing migrations first
- If MCP not configured → provide instructions to set up PostgreSQL MCP

## Usage Example

```
User: /silk-optimizer /api/products/search

Skill:
1. Queries Silk for latest /api/products/search request
2. Finds 89 queries (N+1 on categories)
3. Locates ProductViewSet and ProductSerializer
4. Suggests adding select_related('category', 'brand')
5. Shows diff with expected improvement (89 → 5 queries)
6. Waits for user confirmation
```

## Configuration

Create `config.json` in skill directory (optional):

```json
{
  "baseUrl": "http://localhost:8000",
  "silkDashboard": "http://localhost:8000/silk",
  "defaultThreshold": {
    "maxQueries": 50,
    "maxDuplicates": 3,
    "slowQueryMs": 100
  }
}
```