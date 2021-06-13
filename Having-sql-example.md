```
SELECT COUNT(Id), Country 
  FROM Customer
 GROUP BY Country
HAVING COUNT(Id) > 10
```
https://www.dofactory.com/sql/having  