--SQL-এর COALESCE() ফাংশনের কাজ হলো একাধিক value-এর মধ্যে প্রথম যে value-টি NULL নয়, সেটি return করা।
SELECT p.ProductName,
       COALESCE(s.SupplierName, 'In-house') AS SupplierName
FROM Products p
LEFT JOIN Suppliers s ON p.SupplierID = s.SupplierID;
