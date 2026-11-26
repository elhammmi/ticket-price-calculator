# Price Calculator – Testing and Bug Fix

## 1. Modified Program Behaviour

I modified the age condition in `price_calculator.py` to correct a boundary error in the price calculation.

**Original code:**
```python
if age <= 13:
    return 50
```

**Modified code:**
```python
if age <= 12:
    return 50
```

According to the requirements:
- **Ages 0–12:** The price is 50 SEK.
- **Age 13:** The price is 100 SEK.

The original condition incorrectly included age 13 in the 50 SEK price category. I fixed this by changing the upper boundary from 13 to 12.

## 2. Differences Between Expected and Actual Test Results

Initially, all existing tests passed. However, when I added the test parameter `(13, 100)`, the new test failed.

- **Test input:** 13
- **Expected result:** 100 SEK
- **Actual result:** 50 SEK

The failed test revealed that the age boundary was incorrect.

After modifying the condition in `price_calculator.py`, all tests passed, including the new test for age 13.

I also added additional test parameters to verify that the price category boundaries work correctly using **boundary value testing**.

## 3. Actions Taken to Make the Tests Pass

I took the following actions to resolve the issue:

- **Added a test case:** I added `(13, 100)` to verify the expected price for a 13-year-old.
- **Identified the error:** I ran the tests and confirmed that the new test failed because the program returned 50 SEK instead of 100 SEK.
- **Modified the condition:** I changed `age <= 13` to `age <= 12` in `price_calculator.py`.
- **Added boundary tests:** I added additional test parameters to check the price category boundaries.
- **Verified the fix:** I ran the tests again and confirmed that all tests passed.