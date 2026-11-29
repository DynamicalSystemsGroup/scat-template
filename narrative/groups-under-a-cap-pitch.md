---
type: narrative
kind: architecture
status: done
title: "Stakeholders under a cap pitch"
description: "The pitch that people enter the data as stakeholders, clustered to fit a cap set for each instance."
claim_type: hypothetical
---

Pitch notes, as given. Source: the mission.

- [[groups-clustered-under-a-cap|The vault holds stakeholders]], and [[cap-setting|an instance setting]] caps their number.
- The cap is set for each vault, in the vault's own configuration. The example vault sets it to 6.
- A stakeholder is named by its role. No stakeholder stands for one identifiable person.
- Reason given: the people in the data are stakeholders under the Chatham House rule, so [[anonymity|no individual is identifiable]].

## Edges told

| from | type | to | note |
|---|---|---|---|
| [[anonymity]] | is addressed by | [[groups-clustered-under-a-cap]] | Participants appear only as stakeholders, so no stakeholder stands for one identifiable person. |
| [[groups-clustered-under-a-cap]] | is provided by | [[cap-setting]] | The cap setting is what fixes the number of stakeholders. The cap is a per-instance parameter; the example vault sets it to 6. |
