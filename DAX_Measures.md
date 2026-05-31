```DAX
Total Sales =
SUM(Sales[Amount])
```

## Total Profit

```DAX
Total Profit =
SUM(Sales[Profit])
```

## YTD Sales

```DAX
YTD Sales =
TOTALYTD(
    [Total Sales],
    Calendar[Date]
)
```
