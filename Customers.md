For resource definition check out [Resources](Resources#customer) page.

1. [List all customers](#list-all-customers)
2. [Create new customer](#create-a-new-customer)
3. [Update a customer](#update-a-customer)
4. [Delete a customer](#delete-a-customer)

##### List all customers
By default this lists all the customers.
```
GET /customers
```
Specifying the filtering parameter `overdue=true` will narrow the results to all the customers which have overdue invoices. 
The `overdue_by=X` parameter can be used to list all the customers which have overdue invoices for more than X days. 
Further filtering can be done by using the following parameters: `email`, `name`, `company`, `active`, `country`, `sales_tax_name`, `sales_tax_number`.
```
GET /customers?active=True&overdue_by=5
```

##### Create a new customer
```
POST /customers
{
    'customer_reference': '5',
    'name': 'John Doe',
    'company': 'ACME Inc.',
    'email': 'johndoe@acme.inc',
    'address_1': 'Funny Road no.4',
    'address_2': null,
    'country': 'US',
    'city': 'Wilmington',
    'state': 'Delaware',
    'zip_code': 9000,
    'extra': 'Tax exempt due to XXX',
    'sales_tax_percent': 24,
    'sales_tax_name': 'VAT'
}
```

##### Update a customer
All the customer's fields are editable. Use `PATCH` for partial update and `PUT` for full update.
```
PATCH /customers/:id
PUT /customers/:id
```

##### Delete a customer
Customer deletion is actually a soft delete. Deleting a customer automatically cancels that customer's subscriptions.
```
DELETE /customers/:id
```