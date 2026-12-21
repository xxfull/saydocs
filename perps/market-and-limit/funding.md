---
metaLinks:
  alternates:
    - https://app.gitbook.com/s/KiKbOTrmqLWnXHD7ZyeJ/jiao-yi/zi-jin-fei
---

# Funding

Funding helps perpetual contracts stay closer to the underlying market even though they have no expiry date.\
YesFi currently settles funding on an **hourly** basis unless the live product configuration says otherwise.

***

### How funding is charged

* Funding is charged on one side only. YesFi deducts funding from the paying side and does not pay it to the other side.
* If the funding rate is greater than 0, only long positions are charged.
* If the funding rate is less than 0, only short positions are charged.
* Whether you are charged depends on your position direction and the sign of the current funding rate.

***

### Funding calculation

$$
\text{Hourly funding} \approx r\times (\text{position size} \times \text{mark price})
$$

The actual funding rate can change **each hour**. Do not extrapolate one historical hour across an entire holding period.

***

### Where the funding rate comes from

The funding rate can combine external market inputs with YesFi's internal position state and exposure balance.

***

### Important notes

* If long and short exposure is effectively balanced, funding for that hour can be zero or near zero.
* Funding rates are dynamic.
* Funding can move value into or out of your position margin **every hour** while the position stays open.
