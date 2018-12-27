### Current Status
Last updated: 12/27/18

## Working
**Security**
* Correcting money accounts and transactions so they can only be seen by the appropriate user.

**Budgets** 
* Writing out method signatures in BudgetResource and starting logic.

## Blockers
* The "findByUserIsCurrentUser" method is created and the build runs, but still does not limit to the current user, the only queries I have gotten to work are static (i.e. accountId = 1)