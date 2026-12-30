# Night of 24 November

The supplied log shows a coordinated password-guessing burst beginning at 01:30 and continuing until about 03:53. It touched 40 staff accounts from unmanaged/unknown devices, with repeated failed password attempts. The affected account that had a successful attempt in the burst was **GCL183**: 17 recorded attempts, 16 failed and one successful at 03:15:04. Its sign-in was to Mail, used password only, came from an unknown device and an address classified as `Other` country.

The log also shows a much larger sequence against GCL140 (336 failed attempts, no success in that burst). Do not confuse this with the compromised account. GCL183's success is the evidence of a password compromise; treat the mailbox and any sessions/tokens as exposed until investigated.

## Immediate response
1. Disable or contain GCL183's sessions and reset its password through the verified identity process.
2. Review mailbox forwarding rules, recovery settings, sent/deleted items and access logs; preserve evidence.
3. Check other services where the same password may have been reused and rotate credentials there.
4. Notify the security lead and the account owner through a trusted channel.
5. Block the observed suspicious sources at the identity/security controls where appropriate, and monitor for repeat attempts.
6. Enable MFA for the account only after confirming a usable factor; require a phishing-resistant passkey or security key for privileged/high-risk access.

## Policy result
Under draft 3, the foreign `Other` location without a matching trip causes a block at rule 4. Even if location data were misclassified as India, GCL183's unmanaged device and 10+ preceding failed attempts in ten minutes would cause a block at rule 5. This shows why the ordered rules must be tested and why the burst should alert responders quickly. The data are synthetic training records; no external address was searched or tested.
