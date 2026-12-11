---
title: "Everyday Maths Made Easy: Loans, Discounts, BMI and Unit Conversions"
seoTitle: "Loans, Discounts, BMI and Unit Conversions Made Easy"
description: "Worked examples with CSRGO's free calculators: how loan EMIs work, why two discounts don't add up, what BMI tells you and the conversions people get wrong."
date: 2026-12-11
weight: 3
area: "tools"
category: "Tools Guide"
thumbnail: "/images/articles/everyday-calculators-and-unit-converters.svg"
icon: "calculator"
author: "Srikanth"
---

Calculators feel too simple to need an explanation. Then you take out a loan, compare two "sale" prices, or read a recipe in Fahrenheit, and it turns out that the arithmetic is easy but knowing *which* arithmetic to do is not.

This article works through common everyday calculations using the free calculators and converters on [CSRGO Tools](https://tools.csrgo.com/). For each one, it explains what the numbers mean so that you can sanity-check the result instead of trusting it blindly.

## Loan EMIs: what you really pay

An **EMI** (Equated Monthly Instalment) is the fixed amount you repay every month on a loan. Each EMI covers that month's interest plus part of the original amount (the *principal*). Early on, most of the payment goes to interest; by the end, most of it goes to principal.

The standard formula is:

> EMI = P × r × (1 + r)<sup>n</sup> ÷ ((1 + r)<sup>n</sup> − 1)

where **P** is the principal, **r** is the *monthly* interest rate (the annual rate divided by 12, then by 100), and **n** is the number of months.

**Worked example:** a loan of ₹5,00,000 at 10% a year for 5 years (60 months).

| | Amount |
|---|---|
| Monthly EMI | ≈ ₹10,624 |
| Total paid over 60 months | ≈ ₹6,37,411 |
| Total interest | ≈ ₹1,37,411 |

Now shorten the term to 3 years. The EMI rises to about ₹16,134, but total interest falls to about ₹80,809, a saving of more than ₹56,000. A longer tenure makes each payment smaller but the loan more expensive overall.

The [Loan EMI Calculator](https://tools.csrgo.com/tools/loan-emi-calculator/) shows the EMI, total payment and total interest side by side. You can enter the tenure in months or years. Try a few tenures before you sign anything.

## Discounts: why 30% + 10% is not 40%

Shops love stacked offers such as "30% off, plus an extra 10% at checkout". The second discount applies to the *already reduced* price, not to the original.

**Worked example:** an item priced at ₹2,499.

- After 30% off: 2,499 × 0.70 = ₹1,749.30
- After an extra 10% off that: 1,749.30 × 0.90 = ₹1,574.37

The total saving is ₹924.63, which is **37%** of the original price, not 40%. To combine discounts, multiply the remaining fractions: 0.70 × 0.90 = 0.63, so you pay 63% and save 37%.

The [Discount Calculator](https://tools.csrgo.com/tools/discount-calculator/) gives the sale price and your saving. For stacked offers, run it twice, using the first result as the second starting price.

## Percentages: three different questions

Most percentage confusion comes from mixing up three questions that sound alike:

1. **What is X% of Y?** For example, 18% of 1,200 is 216.
2. **X is what percent of Y?** For example, 216 is 18% of 1,200.
3. **What is the percentage change from A to B?** For example, from 1,200 to 1,500 is a 25% increase, but from 1,500 back to 1,200 is only a 20% decrease, because the starting point changed.

The third question is the one people most often get wrong, especially with salaries, prices and exam marks. The [Percentage Calculator](https://tools.csrgo.com/tools/percentage-calculator/) handles all three, so pick the mode that matches your question.

## Splitting a bill

The [Tip Calculator](https://tools.csrgo.com/tools/tip-calculator/) adds a tip percentage to a bill and divides the total between people. It removes the awkward moment at the end of a group dinner, and it makes it easy to see the difference between tipping on the pre-tax and post-tax amount.

## BMI: a screening number, not a diagnosis

**Body Mass Index** is your weight in kilograms divided by the square of your height in metres. For someone who weighs 70 kg and is 1.75 m tall:

> 70 ÷ (1.75 × 1.75) ≈ 22.9

The usual adult categories are below 18.5 (underweight), 18.5 to 24.9 (normal), 25 to 29.9 (overweight) and 30 or above (obese). Some health authorities use lower cut-offs for South Asian adults.

BMI is useful as a quick population-level screen. It does not distinguish muscle from fat, and it does not apply in the same way to children, pregnant people or athletes. The [BMI Calculator](https://tools.csrgo.com/tools/bmi-calculator/) gives you the number. Any decisions about your health belong in a conversation with a doctor.

## Age, precisely

"How old is someone?" sounds simple until you need it in years, months *and* days, for a form, an eligibility cut-off or a milestone birthday. Month lengths vary and leap years exist, so counting by hand is error-prone. The [Age Calculator](https://tools.csrgo.com/tools/age-calculator/) handles both.

## Unit conversions people get wrong

### Temperature is not a simple multiplication

Converting Celsius to Fahrenheit needs an offset as well as a scale:

> °F = °C × 9/5 + 32

So 37 °C is 98.6 °F, and 100 °F is about 37.8 °C. A quick mental estimate is "double it and add 30", but use the [Temperature Converter](https://tools.csrgo.com/tools/temperature-converter/) when accuracy matters, for example in cooking or medicine. It also handles Kelvin.

### Storage: why your 1 TB drive shows 931 GB

Drive makers use decimal units, where 1 TB is 10<sup>12</sup> bytes. Operating systems often report sizes in binary units, where a "gigabyte" is really 1,024<sup>3</sup> bytes. 10<sup>12</sup> ÷ 1,024<sup>3</sup> ≈ 931, so nothing is missing. The [Data Storage Converter](https://tools.csrgo.com/tools/data-storage-converter/) converts between bytes, KB, MB, GB and TB, so you can check plan limits and file sizes.

### Fuel efficiency runs in opposite directions

India and much of the world measure fuel efficiency in **km per litre**, where higher is better. Europe often uses **litres per 100 km**, where lower is better, and the US uses **miles per US gallon**.

15 km/L is about 35.3 US mpg. The [Fuel Efficiency Converter](https://tools.csrgo.com/tools/fuel-efficiency-converter/) handles the inversion for you.

### The rest

For everything else, CSRGO Tools has dedicated converters:

- [length](https://tools.csrgo.com/tools/length-converter/), [weight](https://tools.csrgo.com/tools/weight-converter/) and [volume](https://tools.csrgo.com/tools/volume-converter/);
- [speed](https://tools.csrgo.com/tools/speed-converter/) and [pressure](https://tools.csrgo.com/tools/pressure-converter/);
- [energy](https://tools.csrgo.com/tools/energy-converter/) and [angles](https://tools.csrgo.com/tools/angle-converter/).

They cover both metric and imperial units.

## When you need more than basic arithmetic

The [Scientific Calculator](https://tools.csrgo.com/tools/scientific-calculator/) handles trigonometric, logarithmic and exponential functions. It is handy for students, and for quick engineering estimates that would otherwise mean opening a spreadsheet.

## Summary

- A longer loan term lowers your EMI but raises the total cost.
- Stacked discounts multiply rather than add.
- Percentage change depends on which number you start from.
- BMI is a rough screen, not a verdict.
- Temperature needs an offset as well as a scale, and storage sizes differ between decimal and binary units.

All of these tools run in your browser, need no sign-up, and are free.

[Browse every calculator and converter](https://tools.csrgo.com/tools/).
