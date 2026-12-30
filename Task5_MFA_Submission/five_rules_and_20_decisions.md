# Five policy rules in simple sentences

1. Always allow the emergency-admin account but raise an alert every time it is used.
2. Allow a service account only from its listed address and with a modern protocol; an old protocol is allowed only while its written exception is still valid.
3. Block old mail protocol and non-India sign-ins unless a matching written exception or a trip covering that date and country exists.
4. Block an unmanaged device when the account has had at least 10 failed attempts in the previous 10 minutes.
5. For Finance, Admin Portal and VPN require password+app or passkey; for normal apps allow passkey/password+app, allow SMS only on managed devices, and ask for a second step in other password-only or unmanaged SMS cases.

## Twenty manual decisions
See `20_manual_decisions.csv`. The rows are selected examples from the supplied sign-in file, including ordinary sign-ins, a travel match, the attack burst and a high-risk app. The policy's first matching rule decides.
