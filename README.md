# OTP Validation Security Issue – Nexa Poker App

## Project Overview
This repository documents a high-severity functional security bug discovered during exploratory testing of the Nexa Poker mobile application.

The issue occurs in the Cashier → Security Code → Retrieve Security Code flow, where an old OTP remains valid even after requesting a new OTP.

This creates a security vulnerability in the account verification process.

---

## Bug Title
Old OTP Accepted After Requesting New OTP in Cashier Security Code Flow

---

## Environment
- Device: Xiaomi Redmi Note 11S  
- OS: Android 14  
- App Version: 12.5.14  
- Build: 2.5.13  
- Network: MTN Nigeria 4G  
- Registration Type: Email  
- Testing Type: Exploratory Testing  

---

## Severity
High  

Reason:  
The issue affects OTP validation logic and may compromise account security by allowing reuse of previously generated authentication codes.

---

## Preconditions
- User must be logged into the Nexa Poker app.
- User must navigate to the Cashier section.

---

## Steps to Reproduce

1. Open Nexa Poker App  
2. Tap on Cashier from the main screen  
3. Tap Security Code  
4. Tap Retrieve Security Code  
5. Tap Get Code to generate an OTP  
6. Wait for the countdown timer to expire  
7. Tap Send Again to request a new OTP  
8. Enter the previously received (old) OTP  
9. Tap Submit  

---

## Expected Result

The system should immediately invalidate any previously generated OTP associated with the request.

When an old OTP is entered and submitted, the system should reject it and display a validation message such as:

"Invalid or expired OTP."

---

## Actual Result

After requesting a new OTP, the previously generated OTP remains valid in the system.

When the old OTP is entered and submitted, the system successfully verifies it and proceeds to the next step of the Retrieve Security Code process.

---

## Impact

- Security vulnerability  
- OTP reuse risk  
- Potential unauthorized access  
- Weak validation logic  
- Compromised account protection mechanism  

---

## Root Cause (Assumption)

The backend does not invalidate previously generated OTP tokens when a new OTP is requested.

OTP lifecycle management may not be properly implemented.

---

## Recommendation

- Immediately invalidate previous OTP once a new OTP is generated.  
- Implement server-side OTP invalidation logic.  
- Enforce single active OTP per request.  
- Add strict expiration validation.  
- Log multiple OTP generation attempts for security monitoring.  

---

## Testing Type Used

- Functional Testing  
- Exploratory Testing  
- Security Testing (Basic Validation Logic Review)

---

## Screenshots

https://github.com/user-attachments/assets/f524405e-b720-4f3f-b00c-28a94798ef88

![Image](https://github.com/user-attachments/assets/d0ce95a2-d95d-4c68-8cb6-6cbbc973b630)

---

## QA Skills Demonstrated

- Security-focused testing  
- OTP validation logic analysis  
- Edge case testing  
- Negative scenario testing  
- Detailed bug documentation  
- Severity assessment  
- Clear expected vs actual comparison  
