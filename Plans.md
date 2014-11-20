For resource definition check out [Resources](Resources#plan) page.

1. [List all plans](#list-all-plans)
2. [Create a plan](#create-plan)
3. [Update a plan](#update-plan)
4. [Disable](#disable-plan)
5. [Add metered feature](#add-metered-feature)

##### List all plans
By default this should list all `public` and `enabled` plans. Including the argument `private=true` this list includes private plans and by including `disabled=true` adds disabled plans as well.
```
GET /plans
```

##### Create a plan
```
PUT /plans
{
    'name': 'Hydrogen',
    'interval': 'month',
    'interval_count': 1,
    'amount': 150,
    'currency': 'USD',
    'trial_period_days': 15,
    'metered_features': [
        {
            'name': '100k PageViews',
            'price_per_unit': 10,
            'included_units': 5
        }
    ],
    'due_days': 10,
    'generate_after': 86400,
    'product_code': 'hyd_3g432556g',
    'enabled': true,
    'private': false,
    'provider': '/providers/1/'
}
```

##### Update a plan
Only `name`, `generate_after` and `due_days` are editable through API.
```
PATCH /plans/:id
```

##### Disable plan
Plans cannot be actually deleted through API but only through the admin interface. They can be only disabled by API and this is what the `DELETE` verb should do.
```
DELETE /plans/:id
```

##### Add metered feature
```
PUT /plans/:id/metered_features
{
    'name': 'Domains',
    'price_per_unit': 35,
    'included_units': 1
}
```