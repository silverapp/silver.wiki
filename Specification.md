Silver is a service for automatic billing. It assigns __customers__ to __plans__ and creates automatic __invoice entries__ .

##### plan definition:
* `(string) interval = 'month'`: One of `day`, `week`, `month` or `year`. The frequency with which a subscription should be billed.
* `(positive int) interval_count = 1`: The number of intervals (specified in the interval property) between each subscription billing. For example, `interval=month` and `interval_count=3` bills every 3 months.
* `(decimal) amount = 0.0000`: The amount in the specified currency to be charged on the interval specified.
* `(string) currency`: Currency in which subscription will be charged.
* `(string) name`: Display name of the plan.
* `(positive int) trial_period_days = NULL`: Number of trial period days granted when subscribing a customer to this plan. `NULL` if the plan has no trial period.
* `(list) metered_features`: A list of plan's [metered features](#metered-feature-definition).
* `(positive int) due_days`: Due days for generated invoice.
* `(positive int) generate_after = 0`: Number of seconds to wait after current billing cycle ends before generating the invoice. This can be used to allow systems to finish updating feature counters.

##### metered feature definition:
It's a feature of which a number of units can be added during billing cycle. At the end of the billing cycle, it's calculated by multiplying `price_per_unit` and the number of reported units. An example of metered feature is `bandwidth`. A metered feature has the following structure.
* `(string) name`: The feature name.
* `(decimal) price_per_unit = 0.0000`: The price per unit.
* `(decimal) included_units = 0.0000`: The number of included units per plan interval.

##### customer definition:
* `(string) customer_reference`: It's a reference to be passed between silver and clients. It usually points to an account ID.
* `(hash) billing_details`: An hash consisting of billing information. None are mandatory and all will show up on the invoice.
  * `(string) name`: The name to be used for billing purposes.
  * `(string) company`: Company to issue invoices to.
  * `(string) address_1`:
  * `(string) address_2`:
  * `(string) country`:
  * `(string) city`:
  * `(string) zip_code`:
  * `(string) extra`: Extra information to display on the invoice (markdown formatted).
* `(decimal) sales_tax_percent = NULL`: Whenever to add sales tax. If null, it won't show up on the invoice.
* `(string) sales_tax_name = NULL`: Sales tax name (eg. 'sales tax' or 'VAT').
* `(boolean) consolidated_billing = False`: A flag indicating [consolidated billing](Consolidated Billing).

##### subscription definition:
* `(plan) plan`: The plan the customer is subscribed to.
* `(customer) customer`: Customer who is subscribed to the plan.
* `(timestamp) trial_end = NULL`: The date at which the trial ends. If set, overrides the computed trial end date from the plan.
* `(timestamp) start_date`: The starting date for the subscription
* `(timestamp) ended_at`: If the subscription has ended (either because it was canceled or because the customer was switched to a subscription to a new plan), the date the subscription ended
* `(string) state = 'active'`: The state the subscription is in. Can be one of the following
    * `inactive`: Subscriptions in this state need to be activated for example by a human review. In this state they will not generate any invoices nor accept any updates to metered features. If not set, the `trial_end` date is set by switching the subscription to `active` state. Also, the `start_date` must be specified when switching from `inactive` to `active`.
    * `active`: Subscriptions in this state generate invoices as normal.
    * `past_due`: This subscription is linked to unpaid invoices which are past due.
    * `on_trial`: The subscription is on trial period.
    * `canceled`: The subscription is scheduled to be canceled at the end of the current period.
    * `ended`: The subscription is ended due to upgrade, cancellation or being unpaid.

###### upsdate subscription metered feature
```
PATCH /subscription/:id/:metered_feature_id
{
    timestamp: 12325453,
    count: 12345.000
    update_type: 'absolute' / 'relative'
}
```

##### invoice definition: TBA
##### invoice entry definition: TBA
##### coupon definition: TBA
##### discount definition: TBA
##### credits definition: TBA
