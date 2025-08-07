# Decimal to Binary Conversion – Two Methods

We are converting the decimal number **777** (base 10) to binary (base 2).

---

## **Method 1 – Repeated Division by 2**

In this method, we divide the decimal number by 2 repeatedly, recording the **remainder** each time.  
The remainder will always be **0** or **1**, which becomes a binary digit.

**Stop condition:** We stop dividing when the quotient becomes **0**.  
At that point, all binary digits have been found.

**Step 1 – Divide and record remainders:**

- 777 ÷ 2 = 388 remainder **1**  
- 388 ÷ 2 = 194 remainder **0**  
- 194 ÷ 2 = 97 remainder **0**  
- 97 ÷ 2 = 48 remainder **1**  
- 48 ÷ 2 = 24 remainder **0**  
- 24 ÷ 2 = 12 remainder **0**  
- 12 ÷ 2 = 6 remainder **0**  
- 6 ÷ 2 = 3 remainder **0**  
- 3 ÷ 2 = 1 remainder **1**  
- 1 ÷ 2 = 0 remainder **1**  ← **Stop here** (quotient is 0)

**Step 2 – Read the remainders from bottom to top:**

`1100001001`

✅ **Answer:** `777₁₀ = 1100001001₂`

---

## **Method 2 – Subtract Powers of 2 (Using log₂ to Find Starting Power)**

**Step 1 – Find the largest power of 2 less than or equal to 777.**

Formula:  
highest power = floor( log₂(777) )

- log₂(777) ≈ 9.6  
- floor(9.6) = 9  
- Largest power is 2⁹ = 512

**Step 2 – Subtract and keep going:**

- 777 − 512 = 265 → mark **1** in 2⁹ place  
- 265 ≥ 2⁸ (256), so: 265 − 256 = 9 → mark **1** in 2⁸ place  
- 9 ≥ 2³ (8), so: 9 − 8 = 1 → mark **1** in 2³ place  
- 1 ≥ 2⁰ (1), so: 1 − 1 = 0 → mark **1** in 2⁰ place  

**Step 3 – Fill in zeros for missing powers:**

- Powers: 2⁹ 2⁸ 2⁷ 2⁶ 2⁵ 2⁴ 2³ 2² 2¹ 2⁰  
- Digits: 1 1 0 0 0 0 1 0 0 1  

✅ **Answer:** `777₁₀ = 1100001001₂`

---

**Both methods confirm the same result.**
