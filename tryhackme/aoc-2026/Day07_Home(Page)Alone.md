# Day-07: Home (Page) Alone [Web Fundamentals]

## Theory

- **HTML** defines a web page’s structure and content using elements such as headings, paragraphs, images, and forms. A page is wrapped in `<html>`, with metadata and styles in `<head>` and visible content in `<body>`.
- **CSS** controls a page’s appearance, including colors, fonts, spacing, and layout. It can be written inside a `<style>` block or loaded separately.
- **JavaScript** adds interactive behavior to web pages; without it, a page can still show static content.
- **DNS** translates human-readable domain names into IP addresses so browsers can connect to web servers.
- **HTTP** defines how browsers and servers exchange requests and responses. `GET` commonly retrieves a page, while `POST` sends submitted form data.
- HTTP headers carry details about a request or response. Status codes such as **200** and **404** indicate whether a request succeeded or the requested resource was not found.
- **HTTPS** uses encryption for traffic between the browser and server, helping prevent others from reading or changing the data in transit.
- A password field in a web form does not make a request trustworthy. A legitimate form should not ask for a computer’s system password.

## WriteUp

### PS — Problem Statement

The phishing email that tricked Wareville offered a fully paid December holiday and directed recipients to `https://tbfc-holiday-2026.thm/confirm`. The attackers had disabled access to the site, but McSkidy saved a copy at the TBFC office. This lab examines how the page works, what the browser displays, how the underlying code is structured, and how the browser communicates with the website.

### Lab Report

#### Task 1: Inspect the phishing page

1. Click **View Site** to open the copied website.
2. Review the rendered page and the accompanying tabs: **The Site**, **The Code**, and **The Request**.
3. Compare what a visitor sees with the website’s underlying code.

**Finding:** The page is styled as a TBFC holiday gift portal and asks visitors to confirm their details, including their system password.

#### Task 2: Review the page structure and styling

1. Study the HTML example and identify how elements such as headings, paragraphs, and images structure a page.
2. Review the CSS example and observe how style rules affect colors, fonts, and layout.
3. Note the role JavaScript plays in adding interactivity.

**Finding:** HTML defines the page content and structure, CSS controls its appearance, and JavaScript can add interactive behavior. The phishing page’s professional appearance comes from its HTML and CSS.

#### Task 3: Understand how a browser locates and requests the site

1. Follow the DNS lookup shown for `tbfc-holiday-2026.thm`.
2. Trace how the browser uses the returned IP address to connect to the web server.
3. Review the HTTP request for `/confirm` and the server’s response.

**Finding:** The illustrated DNS lookup resolves `tbfc-holiday-2026.thm` to `10.10.87.42`. The browser requests `/confirm` with HTTP, and the server responds with status `200 OK` and HTML content.

#### Task 4: Review HTTP methods and form submission

1. Compare the roles of `GET`, `POST`, and other HTTP methods described in the lab.
2. Review the page’s form code and identify its `POST` method and submit button.
3. Note which fields the form sends when submitted.

**Finding:** Opening the page uses a `GET` request; submitting the form sends a `POST` request. The page’s password field asks for the visitor’s current system password, which the lab identifies as a warning sign.