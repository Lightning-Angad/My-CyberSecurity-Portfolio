# Day-15: Who Turned Out the Lights [Network Traffic Analysis]

## Theory

- A **packet capture** records network packets, allowing analysts to inspect traffic exchanged between devices.
- Wireshark’s packet list shows fields such as packet number, time, source, destination, protocol, and a brief info summary.
- A **display filter** narrows the visible packets to traffic of interest. For example, `http` displays HTTP traffic.
- **Follow HTTP Stream** reassembles related packets into a readable conversation, including requests and responses.
- HTTP headers provide context about a request. The **User-Agent** identifies the client software, while an **Authorization** header may carry credentials.
- Base64 is an encoding format, not encryption. Base64-encoded content can be decoded without a secret key, so it does not protect credentials.

## WriteUp

### PS — Problem Statement

Before the generator took over during Wareville’s blackout, McSkidy’s SOC saved a packet capture that she had not yet investigated. The capture contains ordinary traffic alongside messages sent by the GET Bandits, including the request to cut power and the trail back to the control page. Use Wireshark to filter the capture, follow conversations, inspect request headers, and identify the attacker’s details.

### Lab Report

#### Task 1: Open the training capture

1. Open `training.pcapng` from the `artefacts` folder in Wireshark.
2. Review the packet list, packet details, and packet bytes panes.
3. Select a packet to see its decoded protocol details.

**Finding:** Wireshark presents the capture as a packet list, with decoded details and raw bytes available for each selected packet.

#### Task 2: Filter HTTP traffic

1. Enter `http` in the display filter bar.
2. Press Enter and review the reduced packet list.
3. Compare the packet number, time, source, destination, protocol, and info columns.

**Finding:** The `http` filter narrows the capture to web requests and responses relevant to the investigation.

#### Task 3: Read a complete HTTP conversation

1. Right-click the first HTTP request in `training.pcapng`.
2. Select **Follow → HTTP Stream**.
3. Find the page name inside the response’s `<title>` tag.
4. Review the `User-Agent` header in a request.

**Finding:** Following the stream reconstructs the request and response as readable text. The `User-Agent` header identifies the client software that sent the request.

#### Task 4: Inspect login request details

1. Filter for requests to `/login` using `http.request.uri == "/login"`.
2. Select the successful request.
3. In the packet details pane, expand **Hypertext Transfer Protocol**, then expand **Authorization**.
4. Review the `Credentials` value and note that it is Base64-encoded rather than encrypted.

**Finding:** The successful login request contains credentials in the `Authorization` header. Base64 encoding does not conceal them from someone who can inspect the traffic.

#### Task 5: Investigate the blackout capture

1. Open `blackout.pcapng` from the `artefacts` folder.
2. Use the same Wireshark panes, display filter, and **Follow HTTP Stream** technique.
3. Trace the GET Bandits’ requests and responses to identify their User-Agent, the page requested to cut the power, the login credentials, and the flag.
4. Submit the flag shown in the capture.

**Finding:** The attacker’s User-Agent is `GET-Bandits/1.0`; the power-cut page is `/admin/blackout`; and the credentials are `gridops:black0ut`. The capture shows the flag.