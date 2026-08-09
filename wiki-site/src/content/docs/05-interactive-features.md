---
title: "Interactive Features"
---

The contact form interaction is managed through a client-side Astro page that collects user input and a server-side API endpoint that processes the submission. The client-side component handles initial validation, honeypot spam detection, and Cloudflare Turnstile CAPTCHA integration, while the server-side component performs rigorous validation, security token verification, and email delivery via Cloudflare Email Service.

## Client-Side Form Handling

The contact form is rendered in `src/pages/contact.astro` and utilizes a standard HTML form structure with specific fields for name, email, subject, and message <sup class="cite" data-ref="cite-src-1" title="src/pages/contact.astro L1-120">1</sup>. The form includes a honeypot field (`#honeypot`) designed to be left empty by legitimate users to detect automated bots.

Client-side JavaScript attached to the form's submit event performs the following actions:
1.  **Honeypot Check**: It immediately returns if the honeypot field contains data, indicating a bot submission.
2.  **Turnstile Verification**: It checks for the presence of a Cloudflare Turnstile token (`cf-turnstile-response`) or a fallback flag (`data-turnstile-failed`). If neither is present, it displays an error message requiring the user to complete the security check.
3.  **Submission**: If validation passes, it sends a `POST` request to `/api/contact` with the form data serialized as JSON.
4.  **Feedback**: It updates the UI with success or error messages in the `#form-message` div and resets the form upon success.

The page also includes a fallback mechanism for Turnstile errors (e.g., due to VPNs or WARP), which allows form submission without a token if the security check fails to load.



## Server-Side API Validation

The server-side logic resides in `src/pages/api/contact.ts` and handles the `POST` request from the client <sup class="cite" data-ref="cite-src-2" title="src/pages/api/contact.ts L1-120">2</sup>. The endpoint performs several layers of validation before processing the email:

1.  **Required Fields**: It checks for the presence of `name`, `email`, `subject`, and `message`, returning a 400 error if any are missing.
2.  **Turnstile Token Verification**: If the `TURNSTILE_SECRET_KEY` environment variable is set (production), it requires a valid Turnstile token. It calls the `verifyTurnstile` helper function to validate the token against Cloudflare's API using the user's IP address. If verification fails or the token is missing, it returns a 403 error.
3.  **Email Format**: It validates the email address format using a regular expression, returning a 400 error if invalid.
4.  **Message Length**: It ensures the message does not exceed 5000 characters, returning a 400 error if it does.



## Email Processing and Delivery

Upon successful validation, the API processes the contact form data into an email message:

1.  **Sanitization**: All user inputs are sanitized using an `escapeHtml` helper function to prevent XSS attacks in the email body.
2.  **Metadata**: The API attaches technical metadata as email headers, including the client IP, user agent, timestamp, and country code.
3.  **Message Construction**: It creates a MIME message with both HTML and plain text versions using the `mimetext` library. The HTML version includes styled content for better readability.

If any step fails, the API returns a 500 error with an appropriate error message.

<div class="cite-sources" hidden>
<div class="cite-src" id="cite-src-1" data-cite="src/pages/contact.astro@de281637efbb#L1-120:d4ca3035">
<div class="cite-src-hd">src/pages/contact.astro L1-120 (showing 40 of 120)</div>
<pre><code>---&#10;import Layout from &#x27;../layouts/Layout.astro&#x27;;&#10;&#10;const title = &#x27;Contact | sddc.info&#x27;;&#10;const description = &#x27;Get in touch with the SDDC.info team for questions about our automated Kubernetes infrastructure projects.&#x27;;&#10;const canonicalURL = &#x27;/contact&#x27;;&#10;const turnstileSitekey = &#x27;0x4AAAAAACsyIo1SFmB1QJcg&#x27;;&#10;---&#10;&#10;&lt;Layout title={title} description={description} canonicalURL={canonicalURL}&gt;&#10;  &lt;div class=&quot;glass-card p-6 mb-6&quot;&gt;&#10;    &lt;h1 class=&quot;text-4xl font-bold text-gradient mb-4&quot;&gt;Get In Touch&lt;/h1&gt;&#10;    &lt;p class=&quot;text-lg text-gray-600 dark:text-gray-300&quot;&gt;Have questions about our infrastructure automation projects? We&#x27;d love to hear from you.&lt;/p&gt;&#10;  &lt;/div&gt;&#10;&#10;  &lt;div class=&quot;glass-card p-6&quot;&gt;&#10;    &lt;form id=&quot;contact-form&quot; class=&quot;max-w-2xl space-y-6&quot;&gt;&#10;      &lt;div&gt;&#10;        &lt;label for=&quot;name&quot; class=&quot;block text-sm font-medium mb-2&quot;&gt;Name *&lt;/label&gt;&#10;        &lt;input type=&quot;text&quot; id=&quot;name&quot; name=&quot;name&quot; required class=&quot;w-full px-4 py-3 rounded-lg border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-800 focus:ring-2 focus:ring-primary-500 focus:border-transparent&quot; /&gt;&#10;      &lt;/div&gt;&#10;&#10;      &lt;div&gt;&#10;        &lt;label for=&quot;email&quot; class=&quot;block text-sm font-medium mb-2&quot;&gt;Email *&lt;/label&gt;&#10;        &lt;input type=&quot;email&quot; id=&quot;email&quot; name=&quot;email&quot; required class=&quot;w-full px-4 py-3 rounded-lg border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-800 focus:ring-2 focus:ring-primary-500 focus:border-transparent&quot; /&gt;&#10;      &lt;/div&gt;&#10;&#10;      &lt;div&gt;&#10;        &lt;label for=&quot;subject&quot; class=&quot;block text-sm font-medium mb-2&quot;&gt;Subject *&lt;/label&gt;&#10;        &lt;select id=&quot;subject&quot; name=&quot;subject&quot; required class=&quot;w-full px-4 py-3 rounded-lg border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-800 focus:ring-2 focus:ring-primary-500 focus:border-transparent&quot;&gt;&#10;          &lt;option value=&quot;&quot;&gt;Select a topic&lt;/option&gt;&#10;          &lt;option value=&quot;general&quot;&gt;General Inquiry&lt;/option&gt;&#10;          &lt;option value=&quot;kubernetes&quot;&gt;Kubernetes Cluster&lt;/option&gt;&#10;          &lt;option value=&quot;provisioning&quot;&gt;Provisioning Server&lt;/option&gt;&#10;          &lt;option value=&quot;hardware&quot;&gt;Hardware Questions&lt;/option&gt;&#10;          &lt;option value=&quot;collaboration&quot;&gt;Collaboration&lt;/option&gt;&#10;        &lt;/select&gt;&#10;      &lt;/div&gt;&#10;&#10;      &lt;div&gt;</code></pre>
</div>
<div class="cite-src" id="cite-src-2" data-cite="src/pages/api/contact.ts@de281637efbb#L1-120:c3960805">
<div class="cite-src-hd">src/pages/api/contact.ts L1-120 (showing 40 of 120)</div>
<pre><code>import { EmailMessage } from &#x27;cloudflare:email&#x27;;&#10;import { env } from &#x27;cloudflare:workers&#x27;;&#10;import { createMimeMessage, Mailbox } from &#x27;mimetext&#x27;;&#10;&#10;// Helper to sanitize HTML content&#10;function escapeHtml(unsafe: string): string {&#10;  return unsafe&#10;    .replace(/&amp;/g, &quot;&amp;amp;&quot;)&#10;    .replace(/&lt;/g, &quot;&amp;lt;&quot;)&#10;    .replace(/&gt;/g, &quot;&amp;gt;&quot;)&#10;    .replace(/&quot;/g, &quot;&amp;quot;&quot;)&#10;    .replace(/&#x27;/g, &quot;&amp;#039;&quot;);&#10;}&#10;&#10;// Helper to verify Turnstile token&#10;async function verifyTurnstile(token: string, secretKey: string, ip: string): Promise&lt;boolean&gt; {&#10;  const formData = new FormData();&#10;  formData.append(&#x27;secret&#x27;, secretKey);&#10;  formData.append(&#x27;response&#x27;, token);&#10;  formData.append(&#x27;remoteip&#x27;, ip);&#10;&#10;  const url = &#x27;https://challenges.cloudflare.com/turnstile/v0/siteverify&#x27;;&#10;  const result = await fetch(url, {&#10;    body: formData,&#10;    method: &#x27;POST&#x27;,&#10;  });&#10;&#10;  const outcome = await result.json();&#10;  return outcome.success;&#10;}&#10;&#10;export async function POST({ request }) {&#10;  try {&#10;    const { name, email: senderEmail, subject, message, &#x27;cf-turnstile-response&#x27;: turnstileToken } = await request.json();&#10;&#10;    // Validate required fields&#10;    if (!name || !senderEmail || !subject || !message) {&#10;      return new Response(&#10;        JSON.stringify({ error: &#x27;All fields are required&#x27; }),&#10;        { status: 400, headers: { &#x27;Content-Type&#x27;: &#x27;application/json&#x27; } }</code></pre>
</div>
</div>

