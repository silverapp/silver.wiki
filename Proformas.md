For resource definition check out [Resources](Resources#proforma) page.

1. [List all proformas](#list-all-proformas)
2. [Retrieve a proforma](#retrieve-a-proforma)
3. [Create a proforma](#create-a-proforma)
4. [Update a proforma](#update-a-proforma)
5. [Add an entry to a proforma](#add-an-entry-to-a-proforma)
7. [Delete an entry from a proforma](#delete-an-entry-from-a-proforma)
8. [Update an entry of a proforma](#update-an-entry-of-a-proforma)
8. [Issue a proforma](#issue-a-proforma)
9. [Pay a proforma](#pay-a-proforma)
10. [Cancel a proforma](#cancel-a-proforma)

##### List all proformas

```
GET /proformas/
```

Available filter parameters: `state`, `number`, `customer_name`, `customer_company`, `provider_name`, `provider_company`, `issue_date`, `due_date`, `paid_date`, `cancel_date`, `currency`, `sales_tax_name`.


##### Retrieve a proforma

```
GET /proformas/:id
```

##### Create a proforma
<pre>
PUT /proformas
{
    'due_date': '2014-10-06',
    'issue_date': '2014-10-01',
    '<b>customer</b>': 'https://api.example.com/customers/32',
    '<b>provider</b>': 'https://api.example.com/providers/45',
    '<b>proforma_entries</b>': [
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

##### Update a proforma
_NOTE_: Modifying a proforma is only possible when it's in `draft` state. Also, take note that the proforma's state cannot be updated through this method.

Use `PATCH` for partial update and `PUT` for full update

```
PUT /proformas/:id
PATCH /proformas/:id
{
    'due_date': '2014-10-06',
    'issue_date': '2014-10-01',
    'customer': 'https://api.example.com/customers/32',
    'sales_tax_percent': 24,
    'sales_tax_name': 'VAT',
    'currency': 'USD'
}
```

##### Add an entry to a proforma
_NOTE_: Adding an entry is only possible when the proforma is in `draft` state.

<pre>
POST /proformas/:id/entries
{
    '<b>description</b>': 'Hydrogen Monthly Subscription for October 2014',
    'unit': 'subscription',
    '<b>quantity</b>': 1,
    '<b>unit_price</b>': 150,
    'product_code': 'hydrogen-subscription',
    'start_date': '2014-10-01',
    'end_date': '2014-10-31',
    'prorated': False
}
</pre>

##### Update an entry of a proforma
_NOTE_: Updating an entry is only possible when the proforma is in `draft` state.
```
PUT /proformas/:id/entries/:entry_id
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

##### Delete an entry from a proforma
_NOTE_: Deleting an entry is only possible when the proforma is in `draft` state.
```
DELETE /proformas/:id/entries/:entry_id
```

##### Issue a proforma
The proforma must be in the `draft` state.
Issuing a proforma follows these steps:
* When `issue_date` is specified, the proforma's `issue_date` is set to this value. If it's not and the proforma has no `issue_date` set, it it set to the current date. 
* If `due_date` is specified it overwrites the proforma's `due_date`
* If the proforma has no `billing_details` set, it copies the `billing_details` from the customer. The same goes with `sales_tax_percent` and `sales_tax_name`
* Sets the proforma status to `issued`

```
PATCH /proformas/:id/state
{
    'state': 'issued',
    'issue_date': '2014-10-01',
    'due_date': '2014-10-06'
}
```

##### Pay a proforma
The proforma must be in the `issued` state.
Paying a proforma follows these steps:
* If `paid_date` is specified, set the proforma `paid_date` to this value, else set the proforma `paid_date` to the current date
* Sets the proforma status to `paid`

__NOTE__: if the provider's selected flow is `proforma`, when a proforma is paid, a proforma is issued and transitioned to `paid` state. 

```
PATCH /proformas/:id/state
{
    'state': 'paid',
    'paid_date': '2014-10-04'
}
```

##### Cancel a proforma
The proforma must be in the `issued` state.
Canceling an proforma follows these steps:
* If `cancel_date` is specified, set the proforma `cancel_date` to this value, else set the proforma `cancel_date` to the current date
* Sets the proforma status to `paid`
```
PATCH /proformas/:id/state
{
    'state': 'canceled',
    'cancel_date': '2014-10-04'
}
```