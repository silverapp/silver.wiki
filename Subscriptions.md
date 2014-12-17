For resource definition check out [Resources](Resources#subscription) page.

1. [Creating a subscription](#creating-a-subscription)
2. [Retrieving a subscription](#retrieving-a-subscription)
3. [Activating a subscription](#activating-a-subscription)
4. [Cancelling a subscription](#cancelling-a-subscription)
5. [Reactivate a subscription](#reactivate-a-subscription)
6. [Update subscription metered feature](#update-subscription-metered-feature)
7. [Extend trial period](#extend-trial-period)

##### Creating a subscription
```
POST /subscriptions
{
    'plan': 'http://api.example.com/plans/1',
    'customer': 'http://api.example.com/customer/32',
    'trial_end_date': null,
    'start_date': '2014-10-18'
}
```
##### Retrieving a subscription
```
GET /subscriptions/:id
```
Will return a subscription object and a list of plans `metered_features`.

##### Activating a subscription
When activating a subscription the following happens:
* the subscription `start_date` is set to the current date if it isn't already set or given in the request
* the subscription `trial_end_date` is computed from `start_date` plus the plan's `trail_period_days`, if it hasn't been already set. If it's provided in the request it is updated instead of being computed.
* the subscription `state` is transitioned to `active`

Some validation must be done in order that the final `start_date` to be earlier or the same day with `trial_end_date`. Also this transition is only available from the `inactive` state.

```
POST /subscriptions/:id/activate
{
    'start_date': '2014-10-18',
    'trial_end_date': '2014-11-3'
}
```

##### Cancelling a subscription
When sending the POST request, a `when` parameter needs to be provided. It can take two values: `now` and `end_of_billing_cycle`.

When cancelling a subscription `now`, a final invoice is issued and the subscription is transitioned to `ended` state.
When cancelling a subscription at the `end_of_billing_cycle` the subscription is only transitioned to the `canceled` state. At the end of the billing cycle a final invoice will be issued and the subscription will be transitioned to the `ended` state.

```
POST /subscriptions/:id/cancel
{
    'when': 'now'
}
```

##### Reactivate a subscription
Subscriptions which are canceled, can be reactivated before the end of billing cycle. The request just transitions a subscription from `canceled` to `active`.
```
POST /subscriptions/:id/reactivate
```

##### Update subscription metered feature
Each subscriptions have metered features buckets corresponding to plan's metered features. Each bucket correspond to a time frame from the plan recurrence cycles.

For example if we have a monthly plan, recurring every month and the subscription `start_date` is '2014-10-8' and `trial_end_date` is '2014-10-23' and `end_date` is '2014-12-17', then the buckets will look like this:
* 2014-10-8 -> 2014-10-23, marked as `trial`
* 2014-10-24 -> 2014-10-31
* 2014-11-1 -> 2014-11-30
* 2014-12-1 -> 2014-12-17

The request `count` is the value to update bucket with and can be positive or negative. The `update_type` can be `absolute` which overwrites the value in that bucket or `relative` which updates bucket with that specific `count`. The bucket is determined by the `date` parameter.

Old buckets can be updated if the bucket's `end_date` plus the plan's `generate_after` seconds is not older than the current time. 
After that the old buckets are frozen and cannot be updated anymore. Any attempt should return `400 Bad Request` with a validation error.

```
PATCH /subscriptions/:id/:metered_feature_id
{
    date: '2014-10-30',
    count: 12345.000
    update_type: 'absolute'
}
```