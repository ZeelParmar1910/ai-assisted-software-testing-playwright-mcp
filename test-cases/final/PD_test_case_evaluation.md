# PD: Test case evaluation (TC11–TC20)

**Status:** evaluation drafted by Claude on 2026-12-23; Zeel still has to confirm it. ✓ = met in the raw version, ✗ = not met.

| TC ID | Correct | Complete | Clear steps | Observable result | Traceable | No duplicate | Problem in the raw version | Change |
|---|---|---|---|---|---|---|---|---|
| TC11 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Precondition did not say that the cart is empty and the user signed out. | Common precondition added. |
| TC12 | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | "Check all product information" was vague. | Every item is checked on its own. |
| TC13 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None. | Only the common precondition added. |
| TC14 | ✗ | ✗ | ✗ | ✓ | ✓ | ✓ | Only the value after two clicks was checked, so the first change could be missed. | The value is read after each click. |
| TC15 | ✗ | ✗ | ✓ | ✗ | ✓ | ✓ | "Not accepted" was unclear, and the first value could influence the second. | Accepted reactions defined; new session for each value. |
| TC16 | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | An already filled cart could change the badge. | Starts with an empty cart. |
| TC17 | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | "The controls" were not named. | All four controls named. |
| TC18 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None. | Step added to read the message. |
| TC19 | ✗ | ✗ | ✓ | ✓ | ✓ | ✓ | Only one related product was opened, and the current product could be in its own list. | Every related product is opened; own product excluded. |
| TC20 | ✓ | ✗ | ✗ | ✓ | ✓ | ✓ | The window size was missing, but the layout depends on it. | Minimum width added. |
