**Frontend:**
* SPA architecture, Yeoman generators
* root VM <-> component VM relation
* inter-component communication
* CORS
* using singleton objects (e. g. auth)

**Backend:**
* multiple DbContexts
* UserManager has its own NBudgetContext instance - solved by using the instance from the OWIN context
* AnotherUserAuthorizeAttribute
* Invitations: database joins vs. redundant invitee/inviter relationships

**Tools:**
* GitHub