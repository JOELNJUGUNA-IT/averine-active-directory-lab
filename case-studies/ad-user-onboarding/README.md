# Active Directory User Onboarding — HR

**Environment:** CyberLab home lab (cyberlab.local), using DC01 and CLIENT01.

## Ticket

Onboard a simulated HR employee. The new domain account should be able to open the HR share without gaining access to Finance.

## Setup and troubleshooting

1. I created the test account `lab.hr01` in the HR organizational unit (OU) and used the existing `HR-User` security group for access.
2. On CLIENT01, `whoami` confirmed that I was signed in as `cyberlab\lab.hr01`, but `whoami /groups` did not show the HR group in that session.
3. On DC01, the account's **Member Of** tab confirmed that `HR-User` membership was already saved. I signed out of CLIENT01, signed back in, and verified that the group appeared as enabled. I did not change either share's permissions.

~~~cmd
whoami
whoami /groups | findstr /i "HR-User"
~~~

![CLIENT01 shows HR-User enabled after a fresh sign-in](screenshots/01-hr-group-enabled.png)

## Validation

I tested both paths in File Explorer from the same `lab.hr01` session on CLIENT01:

- **HR:** `\\DC01\HR-Shared` opened and listed files.
- **Finance:** `\\DC01\Finance-Shared` returned a permission error.

![HR share opens and lists files](screenshots/02-hr-share-opened.png)

![Windows denies access to the Finance share](screenshots/03-finance-access-denied.png)

## Takeaway

The OU organizes the user account; the security group is used to grant access. Checking both Active Directory and the client's sign-in session helped me verify the membership without changing folder permissions. The test verified folder listing and access denial, not write permissions.
