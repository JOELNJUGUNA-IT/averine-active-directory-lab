# Active Directory User Transfer: HR to Finance

## Scenario

In my `cyberlab.local` home lab, I simulated an employee transfer from HR to Finance. The existing test account, `lab.hr01`, needed Finance share access and no longer needed HR share access.

## Change

On DC01, I removed `lab.hr01` from `HR-User` and added it to `Finance-Users`. I kept `Domain Users` and left the account's OU and both share permissions unchanged.

On CLIENT01, I signed out and back in as `lab.hr01`. I ran `whoami /groups` and confirmed that `Finance-Users` was enabled and `HR-User` was no longer listed.

## Results

| Share | Before | After |
|---|---|---|
| `\\DC01\HR-Shared` | Opened | Access denied |
| `\\DC01\Finance-Shared` | Access denied | Opened |

I tested whether the shares could be opened. I did not test write permissions.

## Evidence

- [Before: HR share opened](screenshots/01-before-hr-share-opened.png)
- [Before: Finance access denied](screenshots/02-before-finance-access-denied.png)
- [After sign-in: Finance group enabled](screenshots/03-finance-group-enabled.png)
- [After: Finance share opened](screenshots/04-after-finance-share-opened.png)
- [After: HR access denied](screenshots/05-after-hr-access-denied.png)