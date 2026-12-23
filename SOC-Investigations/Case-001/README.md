# SOC Case 001 — SSH Authentication Investigation

## 1. Case Overview

Investigation Type: SSH Authentication Analysis

Environment: Kali Linux (Simulated Lab)

Objective: Identify and analyse suspicious SSH authentication activity.

## 2. Scenario

The investigation involved reviewing SSH authentication records
to identify unusual login behaviour.

The observed activity included:
- Failed login attempt using the username `admin`.
- Failed login attempt using the username `test`.
- Successful login using the username `kali`.
- All attempts originated from the same source IP address.

## 3. Evidence Analysis

Key observations:

- Multiple failed authentication attempts occurred.
- A successful login followed the failed attempts.
- The same source IP was associated with the observed attempts.
- A successful SSH session was established.

## 4. Investigation Findings

The sequence of failed login attempts followed by a successful
login could indicate possible password guessing activity.

However, the available evidence does not establish whether
the activity was malicious or authorised.

## 5. Conclusion

The activity was considered suspicious and warranted further
investigation.

There was insufficient evidence to confirm a successful attack.

## 6. Recommended Further Investigation

- Verify the source IP address and device owner.
- Review authentication logs for additional activity.
- Examine commands executed after login.
- Check for privilege escalation.
- Confirm the login with the system owner.

## 7. Skills Demonstrated

- SSH authentication analysis
- Linux log investigation
- Security event interpretation
- Incident analysis
- Evidence-based reporting
