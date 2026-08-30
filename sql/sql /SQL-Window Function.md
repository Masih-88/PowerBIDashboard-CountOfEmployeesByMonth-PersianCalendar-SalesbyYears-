# SQL Window Functions: Finding Minimum Cost per Customer

This query uses the `RANK()` window function to find the product with the **lowest total cost** for each customer purchase order.

```sql
SELECT S.*
FROM (
    SELECT 
        [ProductKey],
        [TotalProductCost],
        [CustomerPONumber],
        RANK() OVER (
            PARTITION BY CustomerPONumber 
            ORDER BY TotalProductCost
        ) AS rnk
    FROM [dbo].[FactResellerSales]
) S
WHERE S.rnk = 1
```

## 🎯 What This Does

- **PARTITION BY CustomerPONumber**: Groups results by each customer order
- **ORDER BY TotalProductCost**: Sorts products by cost (lowest first)
- **RANK()**: Assigns rank 1 to the lowest cost product(s) in each group
- **WHERE S.rnk = 1**: Filters to show only the lowest cost products

##  Query Results (First 10 Rows)

| ProductKey | TotalProductCost | CustomerPONumber | rnk |
|------------|------------------|------------------|-----|
| 502 | 199.8519 | PO10034131333 | 1 |
| 499 | 601.7437 | PO10034147207 | 1 |
| 505 | 199.8519 | PO10034199265 | 1 |
| 360 | 2211.6200 | PO10063170594 | 1 |
| 551 | 144.5938 | PO10092175090 | 1 |
| 482 | 13.4492 | PO10121172172 | 1 |
| 579 | 755.1508 | PO1015113846 | 1 |
| 556 | 77.9176 | PO1015173047 | 1 |
| 218 | 27.1704 | PO10179161655 | 1 |
| 436 | 360.9428 | PO10208178066 | 1 |

### 

- **10 rows shown** (full query returns more)
- Some customers have **multiple products with the same minimum cost** (rank = 1)
- Example: PO1044146896 has two products (565 and 585) with the same cost


- **Most cost-effective products** for each customer
- **Pricing patterns** across different purchase orders
- **Opportunities** for upselling or cross-selling
