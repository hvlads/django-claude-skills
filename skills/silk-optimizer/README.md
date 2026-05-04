# Silk Optimizer

Automatically detects and fixes N+1 queries, missing indexes, and performance issues using Django Silk profiling.

## Features

- **N+1 Query Detection**: Identifies duplicate queries and suggests `select_related()`/`prefetch_related()` fixes
- **Slow Query Analysis**: Finds queries > 100ms and suggests indexes
- **Serializer Optimization**: Converts `SerializerMethodField` to `source=` or `annotate()` where possible
- **Field Filtering**: Suggests `only()` for unused fields
- **Automatic Fixes**: Generates code diffs and applies changes with your approval

## Prerequisites

1. **Django Silk**: Install and configure in your Django project
   ```bash
   pip install django-silk
   ```

2. **PostgreSQL MCP**: Configure MCP server for Claude Code to query Silk database
   - Add to your Claude Code MCP settings
   - Point to your Django project's database

## Installation

1. Copy the skill directory to your project:
   ```bash
   cp -r skills/silk-optimizer ~/.claude/skills/
   ```

2. (Optional) Copy and configure `config.example.json`:
   ```bash
   cp skills/silk-optimizer/config.example.json ~/.claude/skills/silk-optimizer/config.json
   ```

3. Update `config.json` with your local settings if needed.

## Usage

### Option 1: Analyze by route path

```bash
/silk-optimizer /api/orders/123/items
```

### Option 2: Analyze specific Silk request

```bash
/silk-optimizer fa28f8d5-3ef7-4f8d-b091-fd16b3dd76f0
```

## Workflow

1. Make a request to your API endpoint (browser/Postman/curl)
2. Invoke the skill with route path or Silk request ID
3. Review detected problems and proposed fixes
4. Approve changes
5. Re-test to verify improvement

## Example Output

```
## Analysis Results

**Route**: /api/orders/123/items
**Total queries**: 156
**Time taken**: 2.3s

### Problems Found:

1. **N+1 Query**: OrderItem querying Product - 142 queries
   - Pattern: `SELECT * FROM products WHERE id = ?`
   - Fix: Add `select_related('product')` in OrderItemViewSet

2. **Slow Query**: Customer lookup (450ms)
   - Missing index on `email` field
   - Fix: Add index to Customer model

**Expected Improvement**: 156 queries → ~10 queries, 2.3s → ~150ms
```

## Configuration

Edit `config.json` to customize:

- `baseUrl`: Your local Django server URL
- `silkDashboard`: Silk dashboard URL
- `defaultThreshold`: Query count and performance thresholds

## Requirements

- Django Silk installed and configured
- PostgreSQL MCP server configured for Claude Code
- Claude Code with MCP support