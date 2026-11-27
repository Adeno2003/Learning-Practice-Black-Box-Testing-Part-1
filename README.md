# Learning Practice 3: Black-Box Testing Part 1

## Application: North Vacation Booking

### Purpose
This assignment uses black-box testing to check the requirements of North Vacation Booking without looking at the application code.

## 1. Equivalence Partition Tables

### Number of Nights

| Partition | Range or Condition | Example | Expected Result |
|---|---|---|---|
| Invalid low | Less than 1 night | 0 nights | ValueError |
| Valid | 1–31 nights | 5 nights | Reservation accepted |
| Invalid high | More than 31 nights | 32 nights | ValueError |

### Number of Guests

| Partition | Range or Condition | Example | Expected Result |
|---|---|---|---|
| Invalid low | Fewer than 1 guest | 0 guests | ValueError |
| Valid standard | 1–5 guests | 3 guests | No extra guest fee |
| Valid additional fee | 6–12 guests | 7 guests | $25 per extra guest per night |
| Invalid high | More than 12 guests | 13 guests | ValueError |

### Check-in and Checkout Dates

| Partition | Condition | Example | Expected Result |
|---|---|---|---|
| Valid | Check-in before checkout | Dec 1–Dec 5 | Reservation accepted |
| Invalid equal | Check-in equals checkout | Dec 1–Dec 1 | ValueError |
| Invalid reversed | Check-in after checkout | Dec 5–Dec 1 | ValueError |

### Availability

| Partition | Condition | Example | Expected Result |
|---|---|---|---|
| Valid | All nights available | All 3 nights available | Reservation accepted |
| Invalid partial | At least one night unavailable | Night 2 unavailable | UnavailableError |
| Invalid all | All nights unavailable | All 3 nights unavailable | UnavailableError |

## 2. Test Cases

All tests use 3 guests, 3 nights, and available dates unless otherwise stated.

| ID | Classification | Partition | Input | Expected Result |
|---|---|---|---|---|
| TC01 | Nights | Invalid low | 0 nights | ValueError |
| TC02 | Nights | Valid | 5 nights | Accepted, total $1,050 |
| TC03 | Nights | Invalid high | 32 nights | ValueError |
| TC04 | Guests | Invalid low | 0 guests | ValueError |
| TC05 | Guests | Valid standard | 3 guests | Accepted, total $650 |
| TC06 | Guests | Valid additional fee | 7 guests | Accepted, total $800 |
| TC07 | Guests | Invalid high | 13 guests | ValueError |
| TC08 | Dates | Valid | Dec 1–Dec 5, 2026 | Accepted, 4 nights |
| TC09 | Dates | Invalid equal | Dec 1–Dec 1, 2026 | ValueError |
| TC10 | Dates | Invalid reversed | Dec 5–Dec 1, 2026 | ValueError |
| TC11 | Availability | Valid | All 3 nights available | Accepted, total $650 |
| TC12 | Availability | Invalid partial | Night 2 unavailable | UnavailableError |
| TC13 | Availability | Invalid all | All 3 nights unavailable | UnavailableError |
| TC14 | Dates | Checkout excluded | Dec 1–Dec 4, 2026 | 3 nights charged, total $650 |

## 3. Price Calculation

The nightly price is $200.

Every valid reservation has a one-time cleaning fee of $50.

Guests over five cost an extra $25 per guest per night.

Example: 7 guests staying 3 nights:

Base cost: 3 × $200 = $600

Extra guests: 7 - 5 = 2

Additional guest cost: 2 × $25 × 3 = $150

Cleaning fee: $50

Total: $600 + $150 + $50 = $800

## 4. How Equivalence Partitioning Helps

Equivalence partitioning helps reduce the number of tests needed. Instead of testing every possible value, I divide the inputs into groups. I select one example from each group to check how the booking system should respond. This saves time while still testing valid and invalid inputs.

## 5. Conclusion

I created equivalence partitions and 14 test cases based on the North Vacation Booking requirements.

The tests cover reservation nights, number of guests, dates, availability, errors, and pricing.

These are designed test cases. No application code was provided, so the tests were not executed.
