# Day-03: Gone Phishing [Phishing]

## Theory

- Phishing is a social engineering attack that uses messages to trick people into revealing information, clicking unsafe links, or taking harmful actions.
- Check the sender’s real email address and inspect where links lead; a familiar display name or polished message does not prove a message is genuine.
- Urgency, alarming subject lines, and attractive offers can be warning signs, but legitimate messages may use them too. Judge the source, destination, and request together.
- A legitimate sender’s account may have been compromised, so unexpected requests should be verified through a trusted second channel.
- Suspicious messages should be reported, and verified through a trusted channel before responding or clicking.

## WriteUp

### PS — Problem Statement

The residents of Wareville received the same email offering a paid December off. McSkidy examined it in the SOC hall, ran the usual checks, and stayed safe. Now it is your turn to review the town’s inbox one message at a time and decide whether each message is phishing or legitimate.

The inbox reveals red flags and explains the verdict after each decision. Apply the checks consistently and clear the pass threshold to receive a flag.

### Lab Report

#### Task 1: Review the inbox messages

1. Open the Wareville inbox using **View Site**.
2. Read each message in order, one at a time.
3. Expand the sender details and check the real email address instead of relying on the display name.
4. Hover over a link, or long-press it on mobile, to inspect its actual destination.
5. Consider the greeting, urgency, offer, sender, link destination, and request together.

**Finding:** The inbox contains 11 emails.

#### Task 2: Judge each message

1. Choose **Phishing** or **Legitimate** for each email.
2. Review the red flags or explanation revealed after answering.
3. Apply what you learned to the next message.
4. Continue until you clear the pass threshold.

**Finding:** The lab provides feedback after each verdict and reveals a flag when the pass threshold is cleared.

#### Task 3: Apply the safe response habit

1. Verify the source, destination, and request before acting.
2. If any check fails, do not click; report the message and confirm through a trusted second channel.

**Finding:** The recommended habit is to report suspicious messages before clicking and verify unexpected requests through a trusted channel.