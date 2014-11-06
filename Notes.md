#### 06 Nov. 2014

* What happens to the `Subscriptions` that are tied to a `Plan` that gets disabled? Should they automatically get canceled?

#### 30 Oct. 2014

* `Offer` resource which lists the plans available to a customer. If there is no offer for customer, than it can be subscribed to any _public plan_.
* Add `Issuing Entity` to which a `Customer` links. The invoice series is per `Issuing Entity`.
* When to issue an invoice: when billing period ends, at the end of trial/at the beginning of subscription, when subscriptions is transitioned from cancel to end
* Consolidated billing by default. It should be per subscription. We also need a way to specify the billing consolidation (eg. per month, every two weeks etc.)
