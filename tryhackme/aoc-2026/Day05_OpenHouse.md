# Day-05: Open House [OSINT]

## Theory

- Open Source Intelligence (OSINT) is information gathered from publicly available sources. Reviewing a public staff page or website does not require hacking or access to private accounts.
- Public information can become useful to attackers when combined. Staff names, roles, email formats, and personal details can help someone craft a convincing targeted message.
- A website’s `robots.txt` file gives search engine crawlers guidance about which paths to index. A path listed there may still be publicly accessible, even if the website does not link to it.
- Documents can contain metadata such as the creator, author, title, and creation date, revealing details not visible when reading the document.
- Reused usernames can connect a person’s accounts across different websites. Searching for a username found in one public source can uncover additional public profile information.

## WriteUp

### PS — Problem Statement

After the town receives the same holiday offer email, McSkidy considers how the sender could have gathered information about Wareville’s residents without stealing anything. The lab explores the public Wareville Gazette website, its staff page, an unlinked page, and an annual report. By examining these sources and their metadata, you build an example of how public details can be combined to make a phishing message more convincing.

### Lab Report

#### Task 1: Review the public town website

1. Open the Gazette website in Firefox on the AttackBox at the provided address.
2. Browse the public pages to see what information is available.

**Finding:** The Gazette’s public site includes news about Wareville, including a report that residents received the same paid December-offer email.

#### Task 2: Gather staff details

1. Open the **Our Team** page.
2. Record the staff names, job roles, and work email addresses.
3. Note the email format shown on the page: `firstname.lastname@gazette.thm`.

**Finding:** The staff page exposes names, roles, and email addresses. Together, these reveal the Gazette’s email format.

#### Task 3: Find an unlinked page

1. Open `http://10.48.128.18/robots.txt` in the browser.
2. Find the path listed after `Disallow:`.
3. Enter that path after the site address and open the page.

**Finding:** A path listed in `robots.txt` leads to a page on the Gazette site that is publicly accessible but not linked from its other pages.

#### Task 4: Inspect the annual report metadata

1. Download the annual report from the unlinked page and save it on the AttackBox.
2. Open a terminal and run `exiftool` on the downloaded PDF in `~/Downloads`.
3. Review the metadata, including the **Author** field.

**Finding:** The report’s metadata includes an author username that is not visible in the document’s normal contents.

#### Task 5: Search for the username

1. Search the username found in the report on the Gazette site.
2. Review the matching page for the associated name, role, email address, and any personal biography details.

**Finding:** The username leads to an unlinked Gazette page containing a real name, job role, work email, and personal biography information—details that could help tailor a phishing email.