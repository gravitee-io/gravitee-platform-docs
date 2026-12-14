---
hidden: false
noIndex: false
description: Check what approvers decided and whether approved calls ran. Use this reference to find, open, and export decisions in History.
---

# Review the decision history

The History page lists approval requests and how they ended. Use it to check what approvers decided and whether the approved calls ran.

## Open the history

1. Open **Human In the Lead**.
2. Click **History**.

<figure><img src="../.gitbook/assets/gamma-hitl-history.png" alt="The History page with the table of decisions"><figcaption><p>The History page lists each approval request and how it ended.</p></figcaption></figure>

The following table describes the columns of the history table:

| Column | Shows |
| --- | --- |
| **Decision** | Approved, Rejected, Expired, or Pending. |
| **Tool** | The tool the agent called. |
| **Proxy** | The proxy that held the call. |
| **Rule** | The rule that held the call. |
| **Grant** | **None** when the request was not approved, **Once**, or the length of a time-based approval. |
| **Decided by** | The approver. A dash when nobody decided. |
| **Decided** | When the decision was made, or the deadline when the request expired. A dash for a pending request. |
| **Tool result** | What happened to the call after the decision. Empty for a pending request. |

The **Tool result** column shows one of the following values:

| Value | Meaning |
| --- | --- |
| **Waiting** | Approved, but the call has not started yet. |
| **Running** | The call is running. |
| **Ran** | The call ran. |
| **Tool error** | The call ran and the tool returned an error. |
| **Time-based** | A time-based approval is in use. |
| **Not run** | The call was rejected or expired, so it did not run. |
| **Unknown** | The gateway could not tell how the call ended. |

## Find an approval

Search by tool, proxy, agent, or rule name. Filter by proxy or decision. By default, the list shows decided and expired approvals. To see pending ones, filter by decision.

## Open an approval

Select the tool name in a row to see the status, the arguments, the decision details, and the rule that held the call. A pending approval also shows the time left before the call is denied.

## Export

Select **Export CSV** or **Export JSON** to download the filtered list. The export holds at most 10,000 approvals.

## Next steps

- [Decide on held tool calls](decide-on-held-tool-calls.md)
- [Create approval rules](create-approval-rules.md)
