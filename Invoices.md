For resource definition check out [Resources](Resources#invoice) page.

1. [List all invoices](#list-all-invoices)
2. [Retrieve an invoice](#retrieve-an-invoice)
3. [Create an invoice](#create-an-invoice)
4. [Update an invoice](#update-an-invoice)
5. [Add an entry to an invoice](#add-an-entry-to-an-invoice)
7. [Delete an entry from an invoice](#delete-an-entry-from-an-invoice)
8. [Update an entry of an invoice](#update-an-entry-of-an-invoice)
8. [Issue an invoice](#issue-an-invoice)
9. [Pay an invoice](#pay-an-invoice)
10. [Cancel an invoice](#cancel-an-invoice)

##### List all invoices

```
GET /invoices/
```

##### Retrieve an invoice

```
GET /invoices/<invoice-id>
```

##### Create an invoice
<pre>
PUT /invoices
{
    'due_date': '2014-10-06',
    'issue_date': '2014-10-01',
    '<b>customer</b>': 'https://api.example.com/customers/32',
    '<b>provider</b>': 'https://api.example.com/providers/45',
    'billing_details': {
        'name': 'John Doe',
        'company': 'ACME Inc.',
        'address_1': 'Funny Road no.4',
        'address_2': null,
        'country': 'US',
        'city': 'Wilmington',
        'state': 'Delaware',
        'zip_code': 9000,
        'extra': 'Tax exempt due to XXX'
    },
    '<b>invoice_entries</b>': [
        {
            'description': 'Hydrogen Monthly Subscription for October 2014',
            'unit': 'subscription',
            'quantity': 1,
            'unit_price': 150,
            'product_code': 'hydrogen-subscription',
            'start_date': '2014-10-01',
            'end_date': '2014-10-31',
            'prorated': False
        },
        {
            'description': 'Prorated PageViews for September 2014',
            'unit': '100k pageviews',
            'quantity': 5.4,
            'unit_price': 10,
            'product_code': 'page-views',
            'start_date': '2014-09-16',
            'end_date': '2014-09-30',
            'prorated': True
        }
    ]
    'sales_tax_percent': 24,
    'sales_tax_name': 'VAT',
    'currency': 'USD',
    'state': 'draft'
}
</pre>

##### Update an invoice
_NOTE_: Modifying an invoice is only possible when it's in `draft` state. Also, take note that the invoice state cannot be updated through this method.
```
PUT /invoices/<invoice-id>
PATCH /invoices/<invoice-id>
{
    'due_date': '2014-10-06',
    'issue_date': '2014-10-01',
    'customer': 'https://api.example.com/customers/32',
    'billing_details': {
        'name': 'John Doe',
        'company': 'ACME Inc.',
        'address_1': 'Funny Road no.4',
        'address_2': null,
        'country': 'US',
        'city': 'Wilmington',
        'state': 'Delaware',
        'zip_code': 9000,
        'extra': 'Tax exempt due to XXX'
    },
    'sales_tax_percent': 24,
    'sales_tax_name': 'VAT',
    'currency': 'USD'
}
```

##### Add an entry to an invoice
_NOTE_: Adding an entry is only possible when the invoice is in `draft` state.
```
PUT /invoices/:id/entries
{
    'description': 'Hydrogen Monthly Subscription for October 2014',
    'unit': 'subscription',
    'quantity': 1,
    'unit_price': 150,
    'product_code': 'hydrogen-subscription',
    'start_date': '2014-10-01',
    'end_date': '2014-10-31',
    'prorated': False
}
```

##### Update an entry of an invoice
_NOTE_: Updating an entry is only possible when the invoice is in `draft` state.
```
PUT /invoices/:id/entries/:entry_id
{
    'description': 'Hydrogen Monthly Subscription for October 2014',
    'unit': 'subscription',
    'quantity': 1,
    'unit_price': 150,
    'product_code': 'hydrogen-subscription',
    'start_date': '2014-10-01',
    'end_date': '2014-10-31',
    'prorated': False
}
```

##### Delete an entry from an invoice
_NOTE_: Deleting an entry is only possible when the invoice is in `draft` state.
```
DELETE /invoices/:id/entries/:entry_id
```

##### Issue an invoice
The invoice must be in the `draft` state.
Issuing an invoice follows these steps:
* When `issue_date` is specified, the invoice's `issue_date` is set to this value. If it's not and the invoice has no `issue_date` set, it it set to the current date. 
* If `due_date` is specified it overwrites the invoice's `due_date`
* If the invoice has no `billing_details` set, it copies the `billing_details` from the customer. The same goes with `sales_tax_percent` and `sales_tax_name`
* Sets the invoice status to `issued`

```
PATCH /invoices/:id/state
{
    'state': 'issued',
    'issue_date': '2014-10-01',
    'due_date': '2014-10-06'
}
```

##### Pay an invoice
The invoice must be in the `issued` state.
Paying an invoice follows these steps:
* If `paid_date` is specified, set the invoice `paid_date` to this value, else set the invoice `paid_date` to the current date
* Sets the invoice status to `paid`
```
PATCH /invoices/:id/state
{
    'state': 'paid',
    'paid_date': '2014-10-04'
}
```

##### Cancel an invoice
The invoice must be in the `issued` state.
Canceling an invoice follows these steps:
* If `cancel_date` is specified, set the invoice `cancel_date` to this value, else set the invoice `cancel_date` to the current date
* Sets the invoice status to `paid`
```
PATCH /invoices/:id/state
{
    'state': 'canceled',
    'cancel_date': '2014-10-04'
}
```