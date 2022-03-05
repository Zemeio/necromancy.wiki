# Speed/turn calculation
## Design
[![](https://mermaid.ink/img/pako:eNqdVMtuwyAQ_JUVp7ZK1JbcrDSn9gt6rCtEzTpGxVABThRV-fdinMbYcfoIBwsxs7O7g9lPUhiBJCPOc4-Pkq8tr-cbmmsIKx5CwVXRqLBjWy69--ywdr3cvMJ8voICpZJ6fdXit-4DUVz3pAkwBpVSC2Y0OnbHjGVvqMy2i9qn2QUWUiDzjdUOktwd6iu0yKRjnHmJsFwWlZEFrlanRQ6pPT6SiFSJbxb5O9r7DCgYC7WxwYiKWwdb6Stom4HlA9wlOn3QSZU9lLaQVrdGz1zNlULno889bT8hJxgvPVqWKk81n-KHziZCB_wp6aEpNAuFSKWg4q49Dh8DzqgN_k0oXGW4cYE2A206a1uV867Rn1xbB45vXYv_1n9to7_YRs_bRn_plo5sW1xqG73QtsU52yzXwtQDq6Z6X4zy_vxmkvKMVju4j-9l8rkc8x0HyHDEdODoMBLTadCx-ryREBRzTWakRltzKcJkix7kJJRcY06ysBVY8kb5nOR6H6jNhwhJnoT0xpKs5MrhjPDGm-edLkjmbYPfpMOAPLD2X3yjrQk)](https://mermaid.live/edit#pako:eNqdVMtuwyAQ_JUVp7ZK1JbcrDSn9gt6rCtEzTpGxVABThRV-fdinMbYcfoIBwsxs7O7g9lPUhiBJCPOc4-Pkq8tr-cbmmsIKx5CwVXRqLBjWy69--ywdr3cvMJ8voICpZJ6fdXit-4DUVz3pAkwBpVSC2Y0OnbHjGVvqMy2i9qn2QUWUiDzjdUOktwd6iu0yKRjnHmJsFwWlZEFrlanRQ6pPT6SiFSJbxb5O9r7DCgYC7WxwYiKWwdb6Stom4HlA9wlOn3QSZU9lLaQVrdGz1zNlULno889bT8hJxgvPVqWKk81n-KHziZCB_wp6aEpNAuFSKWg4q49Dh8DzqgN_k0oXGW4cYE2A206a1uV867Rn1xbB45vXYv_1n9to7_YRs_bRn_plo5sW1xqG73QtsU52yzXwtQDq6Z6X4zy_vxmkvKMVju4j-9l8rkc8x0HyHDEdODoMBLTadCx-ryREBRzTWakRltzKcJkix7kJJRcY06ysBVY8kb5nOR6H6jNhwhJnoT0xpKs5MrhjPDGm-edLkjmbYPfpMOAPLD2X3yjrQk)

## Relevant attributes
Character has:
1. Speed
2. Wt (wait)

## Example:
Wait beings at 100. The calculation is done, then, in the following way.

Character1: Speed = 7
Character2: Speed = 10
Character3: Speed = 8
Character4: Speed = 8

Characters start with a random Wt from 50-100.
C1: 63
C2: 79
C3: 63
C4: 64

C1 -> ceiling(63/7) -> 9
C2 -> ceiling(79/10) -> 8
C3 -> ceiling(63/8) -> 8
C4 -> ceiling(64/8) -> 8

Smaller number = 8
Update Wt
C1 -> 63 - 8*7 = 7
C2 -> 79 - 8*10 = -1
C3 -> 63 - 8*8 = -1
C4 -> 64 - 8*8 = 0

C2, C3 and C4 should act
Tiebreaker1: smaller Wt
C4 is ruled out
Tiebreaker2: Greater speed
The order will be C2 -> C3 -> C4

Every time someone acts, they gain additional Wt based on their sum of actions (delay).
