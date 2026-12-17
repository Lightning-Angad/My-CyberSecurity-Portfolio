# Day-13: Neighbourhood Watch [SOC Fundamentals]

## Theory

- A **Security Operations Centre (SOC)** monitors an organization’s systems and investigates activity that may indicate a security problem.
- An **event** is a recorded action on a device or network. A **log** stores records of events for later review.
- **Host sources** generate logs on devices such as laptops, workstations, and servers. **Network sources** record traffic between devices, such as firewall or DNS activity.
- A **SIEM** (Security Information and Event Management) system collects logs centrally, normalizes them into a common format, and applies detection rules.
- An **alert** is activity flagged by a detection rule for review. An **incident** is a confirmed security problem supported by evidence; an alert alone is not proof.
- A **hand-off** passes an investigation to another analyst. It should distinguish observed evidence from conclusions and clearly state the next action.

## WriteUp

### PS — Problem Statement

McSkidy is on duty in Wareville’s SOC as the town experiences a blackout. The lab introduces how a SIEM gathers logs from host and network sources, applies detection rules, and raises alerts for analysts to investigate. McSkidy reviews a generator alert, then follows the evidence around the Grid Training Centre controller and prepares a careful hand-off for the next analyst.

### Lab Report

#### Task 1: Understand how a SIEM works

1. Review the host sources, including the school laptop, bank server, hospital workstation, and grid controller.
2. Review the network sources, including the firewall and DNS server.
3. Follow how logs are collected, detection rules identify activity, and alerts reach an analyst.

**Finding:** A SIEM centralizes and correlates logs from host and network sources, then raises alerts when detection rules match activity.

#### Task 2: Distinguish events, alerts, and incidents

1. Read the generator alert for **08:05**, showing source `MCSKIDY-SOC`, destination `HOUSE-GENERATOR`, and the event “Generator controller accessed.”
2. Compare the alert time, source, and destination with the maintenance schedule.
3. Classify the activity based on the evidence provided.

**Finding:** The controller access at **08:05** matches the scheduled daily generator status check, so it is expected activity. An event can trigger an alert without being a confirmed incident.

#### Task 3: Investigate the grid controller alert

1. Review the timeline for the grid controller heartbeat loss, raised at **08:15**.
2. Compare each destination against the approved list: `updates.wareville.local` and `soc.wareville.local`.
3. Pin the repeated connection to the unapproved destination and the heartbeat stopping immediately afterward.
4. Escalate the alert for investigation rather than closing it or declaring a confirmed attack.

**Finding:** `GRID-TRAIN-01` connected three times to the unapproved IP address `10.10.24.19` at **08:13**; its heartbeat stopped at **08:14**. The records support escalating this lead but do not establish who made the connection or what happened.

#### Task 4: Write the analyst hand-off

1. Record the affected asset: `GRID-TRAIN-01`.
2. State the observed evidence: it contacted an unapproved destination three times before its heartbeat stopped.
3. Specify the next action: escalate for further investigation.
4. Keep observations separate from conclusions that the available evidence does not support.

**Finding:** The hand-off preserves the verified timeline and next action without claiming an attacker or cause that has not been established. The completed patrol recovers the flag `THM{EVIDENCE_B4_CL41MS}`.