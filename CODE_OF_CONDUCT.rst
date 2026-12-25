Code of Conduct
===============

We promise to make our community **friendly**, **safe**, and **fair** to everyone.

We promise to create an environment that respects and promotes the **dignity**,
**rights**, and contributions of every **individual**, **regardless** of race,
ethnicity, caste, skin color, age, physical characteristics,
neurological diversity, disability status, biological or social gender,
gender identity or expression, sexual orientation, language,
philosophy or religious beliefs, nationality or social origin,
socioeconomic status, education level, or **any** of other identity attributes.

All sincere participants and those who abide by our code of conduct
shall have **equal** rights to participate.

Although there may be differences in our respective social norms, we all
strive to meet the community's expectations for positive behavior. We also
understand that due to differences in culture, background, or native language,
others may interpret our words and actions **differently** from our original
intentions.

Considering the above, we promise to treat each other with caution and
adhere to the following common values as our code of conduct.

About the group declarations, voting thresholds and composition
required for each level of disposal, judgment logic and
authority hierarchy for power escalation/demotion and others about
**governance**, see `GOVERNANCE.rst <./GOVERNANCE.rst>`_.

Restricted behaviour
--------------------

We agree to restrict the following behaviors within the community.

We **DO NOT** consider these things harmful,
but they should be **restricted**.

- **Promotional materials** -- Share marketing or other commercial
  content in a way that does not comply with community norms.
- **Incorrect source indication** -- The source of the contributed
  content is not correctly indicated.
- **Off-topic flooding** -- Repeatedly posting content that is
  unrelated to the community's purpose or the ongoing discussion.
- **Deliberate ambiguity** -- Expressing oneself in a way that is
  intended to evade or undermine this Code of Conduct while
  appearing compliant.
- **Spamming** -- Sending excessive or repetitive messages that
  disrupt normal communication.

Restricted behaviours are generally addressed through **routine**
or **moderate** handling. Repeated or intentional violations may be
escalated. See `GOVERNANCE.rst <./GOVERNANCE.rst>`_ for the grading
of disposal.

Harmful Behaviour
-----------------

We prohibit the following behaviors within the community.

We believe that these things are harmful to anyone else.

The occurrence, threat, or promotion of these behaviors shall be deemed a
violation of this Code of Conduct.

- **Harassment** -- Unwanted conduct that violates another person's
  boundaries. An explicit request to stop is sufficient to establish
  a violation, but is not required when the conduct is already clearly
  inappropriate.
- **Personal attacks** -- Making insulting, derogatory, or contemptuous
  remarks towards community members or groups.
- **Stereotypes or discrimination** -- Judging the personality or
  behavior of others based on unchangeable identities or characteristics.
- **Sexualization** -- Engaging in intimate behavior that is
  generally considered inappropriate in a community setting or purpose.
- **Violation of confidentiality** -- Unauthorized sharing or
  use of personal or private information of others.
- **Violence or threat** -- Committing, inciting, or threatening
  violence and other harm to any group.
- **False identity** -- Impersonating someone for any reason,
  or impersonating someone to evade regulatory measures.
- **Improper dissemination** -- Failure to responsibly present content
  that includes, links to, or describes any other restricted behavior.
- **Abuse of authority** -- Using any governance role or group
  membership to intimidate, retaliate against, or unfairly dispose of
  another member, or to obstruct the reporting and handling process.
- **Other harmful conduct** -- Any conduct not listed above that causes
  material harm to community members or the community itself.

Reporting
---------

Even if community members cooperate to the best of their ability,
conflicts may **still** arise. Not all conflicts involve violations
of this code of conduct. This code aims to reinforce encouraged
behavior and norms that help prevent conflicts and minimize harm.

About the declaration of reportee and VI, see
`GOVERNANCE.rst <./GOVERNANCE.rst>`_.

How to report
~~~~~~~~~~~~~

Timely reporting is crucial when an event occurs.
To report possible violations, please report to
**reportee** email.

You can report to **multiple** reportees simultaneously.

After submission
~~~~~~~~~~~~~~~~

When a reportee receives your report, they will return the original
report text together with a unique hash as confirmation.

If you have submitted the same report to multiple reportees, you should
then notify the remaining reportees that the matter has been picked up
by one reportee, by sending them a **stop** message carrying that hash.
Do **not** disclose the contact address of the handling reportee to the
other reportees.

The handling reportee will either forward the case to a VI for voting,
or close it with a stated reason.

After closure, it can be resubmitted to different reporters, but the
reason for the previous closure and new evidence must be attached to
prevent unlimited retries.

A reportee should resolve or close a case within **32 hours**,
otherwise the community may replace or downgrade this position at any time.

Reporting flow
~~~~~~~~~~~~~~

The end-to-end flow of a report is fixed as follows:

1. **Submit** -- The reporter sends the report to one or more reportees.
2. **Acknowledge & stop** -- One reportee returns the report text with a
   unique hash; the reporter sends a **stop** carrying that hash to the
   other reportees already contacted.
3. **Request a vote** -- The reporter presents the **hash + report text**
   to a VI to request that a vote be opened.
4. **Verify** -- The VI asks the handling reportee whether the hash and
   content are valid. A vote **MUST NOT** be opened on an unverified or
   forged hash.
5. **Vote** -- Once verified, the VI opens the vote on the GitHub Project.
   The result is tallied as "assent : veto : abstain" and the passing
   threshold follows the graded disposal defined in
   `GOVERNANCE.rst <./GOVERNANCE.rst>`_.
6. **Archive** -- The result is written to
   ``governances/changes/<hash>.rst`` and made public, regardless of
   whether the motion passed.

Every step is archived with a signature. No step may be silently skipped.

Reporting abuse of authority
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Reports concerning **abuse of authority** are handled as a **severe**
disposal. To preserve fairness, in the dual-signature step the signatories
**MUST NOT** include either the reporter or the reported party.
See `GOVERNANCE.rst <./GOVERNANCE.rst>`_.

Handling and remediation
------------------------

If the community confirms through investigation that there is a
violation of this code of conduct, the following **graded handling**
mechanism will be followed to determine the most appropriate injury
compensation plan based on the impact of the incident on relevant
personnel and the overall community. According to the severity of
the violation, lower level handling measures can be skipped.

- **Routine** (reminder, warning) -- May be decided by a single
  designated role.
- **Moderate** (suspension of eligibility, requiring a public apology)
  -- Requires agreement by more than half (>1/2) of the group.
- **Severe** (permanent removal, matters involving core members,
  public statement) -- Requires agreement by more than half (>1/2) of
  both the group and the signatories, followed by dual signature.
- **Emergency** (ongoing real-world harm) -- Any member may impose a
  temporary freeze first, and complete the process within 24 hours.

Each vote offers three choices: **assent**, **veto**, **abstain**.
The tally is recorded as "assent : veto : abstain".

In a **small project** where every group is a monogroup, governance
degrades to **arbitration**: severe disposal is frozen and archived
pending the involvement of multiple parties, and arbitration opinions
carry no binding force.

Every action, whether successful or not, MUST be archived with a
signature under ``governances/changes/`` and made public. See
`GOVERNANCE.rst <./GOVERNANCE.rst>`_.

Ranges
------

This code of conduct applies to **all** spaces within the community,
as well as to individuals formally representing the community in
public or other settings. Representative behaviors of the community
include but are **not limited** to: using official email addresses;
publishing content through official social media accounts; attending
online or offline events as a designated representative.
