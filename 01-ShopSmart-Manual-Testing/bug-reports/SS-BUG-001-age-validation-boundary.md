# SS-BUG-001 – Registration rejected on the user's 18th birthday


 **Feature** :Registration 
**Environment** :Windows 10 (24H2)– Chrome 158.0.8127.108 (64-bit)
 **Test date** :15 Dec 2026
**Severity**: Medium 
**Priority**:Medium 
**Status** :Open 
 **Reproducibility** : 2/2 (confirmed twice) |

## Title
Registration is rejected with "Customer must be 18 years old." when the user turns 18 on the registration date

## Preconditions
User is not logged in.

## Steps to Reproduce
1. Open (https://practicesoftwaretesting.com/auth/register)
2. Enter a valid First name and Last name
3. In "Date of Birth", enter a date exactly 18 years before today (on 15 Dec 2026: 2008-12-15)
4. Fill in all other required fields with valid data
5. Click "Register"

## Actual Result
Registration is not completed, and the message "Customer must be 18 years old." is displayed.

## Expected Result
Registration should be completed, as the user is exactly 18 years old on the registration date.
 
## Boundary Value Analysis

 Date of Birth         Age on 14 Dec 2026                Expected                Actual      Result 

 2008-12-13           18 years + 1 day                   Allowed               Allowed     ✅ Pass 
 2008-12-14           Exactly 18                       Allowed                 Rejected    ❌ Fail 
 2008-12-15           17 years                           Rejected              Rejected    ✅ Pass 

## Additional Information
The age check appears to exclude the 18th birthday itself .


## Attachment
🎥 [Watch the video](./SS-BUG-001-screenshot.mp4)
