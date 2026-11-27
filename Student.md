SELECT 
    productCode,
    quantityOrdered,
    SUM(quantityOrdered * priceEach) AS totalPrice
FROM orderdetails
GROUP BY productCode, quantityOrdered;

SELECT 
    checkNumber,
    MAX(amount) AS highestAmount
FROM payments
GROUP BY checkNumber;