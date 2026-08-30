
select [ProductID],[ProductName],[UnitPrice],[CategoryID],[UnitsInStock]
from [dbo].[Products]
where [UnitPrice] = ( select min ( [UnitPrice])
                       from [dbo].[Products])
