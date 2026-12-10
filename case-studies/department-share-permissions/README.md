# Active Directory Department Share Permissions

## Objective

I tested whether HR and Finance users could access their own department's
network share and whether Windows blocked access to the other department's share.

## Lab setup

- Domain: `cyberlab.local`
- File share host: `DC01`
- Test workstation: `CLIENT01`
- Test accounts: `sarah.hr` and `david.finance`

## Validation results

I signed in as each test user on `CLIENT01` and opened the share paths
using **Win + R**.

| Account | Share | Result | Evidence |
| --- | --- | --- | --- |
| `sarah.hr` | `\\DC01\HR-Shared` | Created a temporary text file | [HR write test](screenshots/01-hr-share-write-test.png) |
| `david.finance` | `\\DC01\HR-Shared` | Windows denied access | [HR access denied](screenshots/02-hr-share-access-denied.png) |
| `david.finance` | `\\DC01\Finance-Shared` | Opened the folder | [Finance access allowed](screenshots/03-finance-share-access-allowed.png) |
| `sarah.hr` | `\\DC01\Finance-Shared` | Windows denied access | [Finance access denied](screenshots/04-finance-share-access-denied.png) |

## Troubleshooting

David's first HR test returned “The network name cannot be found” after I
entered the share path directly in Command Prompt. I retried using **Win + R**.
Windows then displayed a message that David did not have permission to access
the share. I recorded that message as the result of the permissions test.