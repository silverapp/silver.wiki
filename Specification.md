Silver is a service for automatic billing. It's focus is subscribing __customers__ to __plans__ and automatic __invoice__ creation.

##### plan definition:
* `(string) interval = 'month'`: One of `day`, `week`, `month` or `year`. The frequency with which a subscription should be billed.
* `(positive int) interval_count = 1`: The number of intervals (specified in the interval property) between each subscription billing. For example, `interval=month` and `interval_count=3` bills every 3 months.
* `(decimal) amount = 0.0000`: The amount in the specified currency to be charged on the interval specified
* `(string) currency`: Currency in which subscription will be charged
* `(string) name`: Display name of the plan
* `(positive int) trial_period_days = NULL`: Number of trial period days granted when subscribing a customer to this plan. `NULL` if the plan has no trial period.
* `(list) meterd_features`: A list of plan's [metered features](#metered-feature-definition).
* `(boolean) livemode = True`: A flag indicating that this plan generate _real_ or _demo_ invoices

##### metered feature definition:
It's a feature of which an unbounded number of units can be added. At the end of the billing cycle, it's calculated by multiplying `price_per_unit` and the number of reported units. An example of metered feature is `bandwidth`. A metered feature has the following structure
* `(string) name`: The feature name
* `(decimal) price_per_unit = 0.0000`: The price per unit
* `(decimal) included_units = 0.0000`: The number of included units per plan interval

##### customer definition:
* `(string) customer_reference`: It's a reference to be passed between silver and clients. It usually points to an account ID.
* `(hash) billing_details`: An hash consisting of billing information. None are mandatory and all will show up on the invoice.
  * `(string) name`: The name to be used for billing purposes
  * `(string) company`: Company to issue invoices to
  * `(string) address_1`: First address line
  * `(string) address_2`: Second address line
  * `(string) country`
  * `(string) city`
  * `(string) zip_code`
  * `(string) extra`: Extra information to display on the invoice
* `(decimal) sales_tax_percent = NULL`: Whenever to add sales tax. If null, it won't show up on the invoice.
* `(string) sales_tax_name = NULL`: Sales tax name
* `(boolean) livemode = True`: A flag indicating that this plan generate _real_ or _demo_ invoices


