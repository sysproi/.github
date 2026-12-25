Governance
==========

This document defines the governance model referenced by our
`Code of Conduct <./CODE_OF_CONDUCT.rst>`_: group declarations, voting
thresholds, disposal grading, and the authority hierarchy for power
escalation and demotion.

Power belongs to **structures**, not individuals. A Code of Conduct whose
enforcement rests on a single maintainer fails the moment that maintainer
leaves or acts in bad faith. We distribute enforcement across groups so
that no single person is a point of failure.

Roles
-----

- **Author** -- Any primary contributor. Listed in
  ``governances/groups/AUTHORS.rst``.
- **Signatory** -- A role that does **not** write code and exists solely
  to provide governance countersigning. Listed in
  ``governances/groups/SIGNATURES.rst``. When no signatory exists, signatory duties
  fall back to the authors.

Groups
------

- **Group** -- A governance unit of **at least two** members. Listed in
  ``governances/groups/GROUPS.rst``.
- **Monogroup** -- A group of exactly **one** member. It **may** exist
  without an entry in any file (ghost state).
- **Comgroup** -- A group that **cannot** participate in normal
  governance. It **must** attach to a monogroup. Listed in
  ``governance/groups/COMGROUPS.rst``.
- **Polygroup** -- The combination of a comgroup and a monogroup. It
  **can** act as a normal group and exists specifically to **prevent a
  single point of failure**. Listed in ``governances/groups/POLYGROUPS.rst``.

A comgroup can never escalate. A group can never escalate into a
signatory, because signatory is an **orthogonal role**, not a group.

Graded disposal
---------------

+-----------+-----------------------------------------+---------------------------------------------------+
| Level     | Examples                                | Decision                                         |
+===========+=========================================+===================================================+
| Routine   | Reminder, warning                       | Decided by a single designated role              |
+-----------+-----------------------------------------+---------------------------------------------------+
| Moderate  | Suspension of eligibility, public       | Agreement by more than half (>1/2) of the group  |
|           | apology                                 |                                                   |
+-----------+-----------------------------------------+---------------------------------------------------+
| Severe    | Permanent removal, matters involving    | Agreement by more than half (>1/2) of group AND  |
|           | core members, public statement          | signatories, followed by dual signature          |
+-----------+-----------------------------------------+---------------------------------------------------+
| Emergency | Ongoing real-world harm                 | Any member may freeze temporarily; complete the  |
|           |                                         | process within 24 hours                          |
+-----------+-----------------------------------------+---------------------------------------------------+

Lower level measures may be skipped according to severity.

Voting
------

Each vote offers three choices: **assent**, **veto**, **abstain**.
The final tally is recorded as "assent : veto : abstain".

Escalation and demotion of authority
------------------------------------

"Escalation" is termed **escalation of authority**; the reverse is
**demotion of authority**. Both are themselves treated as a **severe**
disposal and follow the severe flow (dual signature).

- **Escalation of authority** -- Raising a group's disposal tier.
  Initiated by a **higher-level** group, and requires the agreement of
  more than half (>1/2) of the group being escalated.
- **Demotion of authority** -- Lowering a group's disposal tier,
  including as a disciplinary measure. May be initiated by **any**
  member as a severe disposal. When demotion is due to **abuse of
  authority**, the dual-signing signatories **MUST NOT** include the
  reporter or the reported party.

Escalation chain (strictly one direction, upward):

    Monogroup -> Group -> Polygroup

- Monogroup -> Group: by adding members; no escalation flow required.
- Group -> Polygroup: by attaching a comgroup; requires escalation
  (severe, dual signature).
- A comgroup can never escalate.
- No group can escalate into a signatory (orthogonal role).

Arbitration (small-project degradation)
--------------------------------------

When **every** group in the project is a monogroup, governance degrades
to **arbitration**:

- Severe disposal is **frozen** and archived, to be completed once
  multiple parties join.
- An arbitration opinion is given by any monogroup independently, is
  recorded, but carries **no binding force**.

A small project may keep its author count at one, provided that more
than three quarters (>3/4) of the group's members assent.

Transparency and archiving
--------------------------

Every action -- whether successful or not -- MUST be archived with a
signature under ``governance/`` and made public.
