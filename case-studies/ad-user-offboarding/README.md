# Active Directory User Offboarding

## Scenario

In my `cyberlab.local` home lab, I simulated an HR request to offboard a departing employee. The goal was to disable a dedicated test account and verify that it could no longer start a new domain sign-in.

## Before offboarding

I created `lab.offboard01` in the HR organizational unit. When `HR-Users` did not resolve, I checked the permissions on `HR-Shared` and confirmed the actual security group was `HR-User` (singular). I added only the test account to that group.

On CLIENT01, `whoami` confirmed I was signed in as `cyberlab\lab.offboard01`. Running `dir \\DC01\HR-Shared` successfully listed two files.

![Test account and successful HR share listing](screenshots/01-before-hr-share-access.png)

## Offboarding action

I signed out of CLIENT01, then disabled `lab.offboard01` in Active Directory Users and Computers on DC01. I did not delete the account or change the group membership or share permissions during the test.

![Active Directory confirms the test account was disabled](screenshots/02-account-disabled.png)

## Validation and outcome

I tried a fresh sign-in on CLIENT01 using the same account and password. Windows rejected the attempt and reported: “Your account has been disabled.”

![CLIENT01 rejects a fresh sign-in for the disabled account](screenshots/03-after-sign-in-result.png)

The test confirmed that a fresh domain sign-in was blocked. It did not test what happens to an already-open session. I left the test account disabled.