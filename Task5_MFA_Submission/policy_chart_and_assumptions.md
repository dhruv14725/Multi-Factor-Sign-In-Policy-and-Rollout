# Task 5: Multi-Factor Sign-In Policy and Rollout

## 1. Policy decision chart

```mermaid
flowchart TD
 A[New sign-in] --> B{Emergency admin?}
 B -- Yes --> C[ALLOW + alert]
 B -- No --> D{Service account?}
 D -- Yes --> E{Approved address and modern protocol?}
 E -- Yes --> F[ALLOW]
 E -- No --> G{Valid written old-protocol exception?}
 G -- Yes --> F
 G -- No --> H[BLOCK]
 D -- No --> I{Old mail protocol?}
 I -- Yes --> J{Exception still valid?}
 J -- Yes --> K[Continue to country check]
 J -- No --> H
 I -- No --> L{Country other than India?}
 L -- Yes --> M{Matching trip for date and country?}
 M -- No --> H
 M -- Yes --> N{10+ failed tries in last 10 min and unmanaged?}
 L -- No --> N
 N -- Yes --> H
 N -- No --> O{High app?}
 O -- Yes --> P{password+app/passkey?}
 P -- No --> H
 P -- Yes --> Q{Managed device?}
 Q -- Yes --> F
 Q -- No --> R[ASK second step]
 O -- No --> S{Passkey or password+app?}
 S -- Yes --> F
 S -- No --> T{password+sms?}
 T -- Yes --> U{Managed device?}
 U -- Yes --> F
 U -- No --> R
 T -- No --> V[ASK second step]
```

**Unclear points and working assumptions:** The policy does not define the timezone for dates, the meaning of `Other` in the country field, or how long a successful second-step challenge remains valid. For this analysis, I treat every non-India value (including `Other`) as foreign; use the timestamp date as the travel date; and treat a successful second-step challenge as applying only to that sign-in. The rule says 10 or more failed tries “in the last 10 minutes (not counting this one)”, so the current attempt is not counted.
