
# Reflected Cross-Site Scripting (XSS)

## 1. Introduction

Cross-Site Scripting (XSS) is a web security vulnerability that allows an attacker to cause a website to execute attacker-controlled JavaScript in another user's browser. The code runs in the security context of the vulnerable website, which means it may be able to interact with the page and access data or functionality available to that site's scripts.

**Reflected Cross-Site Scripting (reflected XSS)** occurs when an application receives data in an HTTP request and includes that data in the immediate HTTP response without safely handling it for the context in which it is inserted.

A common example is a search page that reads a query parameter and displays it back to the user. If the application inserts the value into HTML without context-appropriate output encoding, an attacker may be able to supply HTML or JavaScript that the browser interprets as code rather than text.

> The vulnerability is called *reflected* because the attacker-controlled input is sent in a request and reflected back in the response. It is not stored persistently by the application.

## 2. How Reflected XSS Works

A typical reflected XSS attack involves three parts:

1. **A vulnerable input:** The application accepts user-controlled data, such as a search term, URL parameter, form field, or request header.
2. **An unsafe response:** The application places that data into the response without encoding or otherwise safely handling it for its output context.
3. **A victim's browser:** A victim visits a crafted URL or submits a crafted request. The browser receives the response and interprets the injected content in the context of the vulnerable website.

The key issue is not simply that an application accepts special characters. Applications routinely need to accept characters such as `<`, `>`, quotes, and ampersands. The problem occurs when untrusted data is placed into an output context where the browser interprets it as markup, script, or another active construct.

## 3. A Simple Example

Imagine a website has a search feature that accepts a term through a URL parameter:

```text
https://insecure-website.com/search?term=gift
```

The server reads the `term` parameter and returns a page containing:

```html
<p>You searched for: gift</p>
```

This is safe only if the application correctly handles the value before inserting it into the HTML response.

Now consider a deliberately vulnerable implementation:

```javascript
const term = new URLSearchParams(window.location.search).get("term");
document.querySelector("#result").innerHTML = `You searched for: ${term}`;
```

The use of `innerHTML` causes the browser to parse the supplied value as HTML. If an attacker supplies markup containing executable script, the browser may interpret it as active content.

For example, a harmless proof-of-concept payload in a controlled test environment is:

```html
<script>alert(1)</script>
```

If the application reflects this input into an executable HTML context without protection, the browser may execute the script. In a real assessment, use a benign proof of concept and only test systems for which you have explicit authorization.

### Request and response flow

A simplified flow looks like this:

```text
Attacker crafts a URL
        |
        v
Victim opens the URL
        |
        v
Browser sends HTTP request
        |
        v
Vulnerable application reads input
        |
        v
Application reflects input into response
        |
        v
Browser parses the response
        |
        v
Injected script may execute in the site's origin
```

The attacker's script does not execute on the server. It executes in the victim's browser, with the origin and privileges of the vulnerable website.

## 4. Why the Browser Executes the Injected Code

Browsers parse HTML and determine how to interpret content based on its location and context. Text placed in an ordinary HTML text node is treated differently from content placed inside a script block, an HTML attribute, a URL, or a CSS context.

For example, these are different output contexts:

**HTML text context**

```html
<p>SEARCH_TERM</p>
```

**HTML attribute context**

```html
<input value="SEARCH_TERM">
```

**JavaScript string context**

```html
<script>
  const searchTerm = "SEARCH_TERM";
</script>
```

A value that is safely encoded for one context may not be safe in another. This is why generic filtering or replacing a few characters is not a reliable XSS defense.

## 5. How an Attacker Delivers a Reflected XSS Attack

Reflected XSS generally requires the victim to make a request containing the attacker's input. Common delivery methods include:

- Sending a crafted link through email, messaging platforms, or social media.
- Placing a link on a website or forum that a victim is likely to visit.
- Using a redirect or another workflow that causes the victim's browser to request a vulnerable endpoint.
- Convincing a victim to submit a form containing the crafted input.

The vulnerable website may be legitimate. The attacker abuses the way that website handles request data, so the browser executes the attacker's code under the website's origin.

A victim should not need to manually copy and paste JavaScript into the browser console for a normal reflected XSS vulnerability to work. The vulnerable application response itself causes the browser to interpret the injected content.

## 6. Potential Impact

The impact of reflected XSS depends on the vulnerable page, the application's architecture, the victim's privileges, browser protections, and the actions available to the injected script.

Potential consequences include:

- **Actions performed as the victim:** Script may interact with application functionality available to the victim, potentially submitting requests or changing account data.
- **Sensitive information exposure:** Script may read information accessible to JavaScript on the page, such as displayed account data or tokens stored in JavaScript-accessible storage.
- **Phishing and interface manipulation:** An attacker may alter page content or display deceptive prompts that appear to belong to the trusted website.
- **Credential theft:** A convincing fake login interface may trick a victim into entering credentials. This is a possible abuse scenario, not an automatic result of every XSS flaw.
- **Abuse of privileged sessions:** If an administrator or other privileged user visits the crafted link, the script may be able to perform actions available to that user's session.

### Important limitation: HttpOnly cookies

An XSS payload cannot directly read a cookie marked `HttpOnly` through `document.cookie`. However, that does not make the application safe from XSS. The browser may still attach the cookie to same-origin requests, allowing injected script to interact with the application as the logged-in user, subject to the application's protections and the browser's security controls.

Similarly, `SameSite` cookies and Content Security Policy (CSP) can reduce some risks, but neither is a substitute for fixing unsafe output handling.

## 7. Reflected XSS vs. Stored XSS vs. DOM-Based XSS

XSS vulnerabilities are commonly grouped by how attacker-controlled data reaches an executable browser context.

| Type | How it works | Typical example |
|---|---|---|
| Reflected XSS | Input arrives in a request and is included unsafely in the immediate response | A search parameter is reflected in the returned HTML |
| Stored XSS | Malicious input is saved by the application and later shown to users | A comment is stored and rendered on a page |
| DOM-based XSS | Client-side JavaScript moves untrusted data into an unsafe DOM sink | A script reads `location.hash` and assigns it to `innerHTML` |

These categories describe different data flows. In practice, an application can have complex flows that combine server-side and client-side behavior.

## 8. How to Identify Reflected XSS

Security testers should follow the data from the request into the response and determine how the browser interprets it.

### Step 1: Identify input points

Look for places where the application accepts user-controlled data, including:

- URL query parameters.
- URL path segments.
- Form fields.
- Search boxes and filters.
- Request headers, where the application reflects them.
- Error messages and other dynamic response content.

### Step 2: Use a unique marker

Submit a harmless, distinctive string, such as:

```text
xss-test-7391
```

Search the response for that exact value. This helps establish whether the input is reflected and where it appears.

### Step 3: Inspect the output context

Determine whether the value appears in:

- HTML text.
- An HTML attribute.
- JavaScript code or a JavaScript string.
- A URL or another context.

Use the browser's developer tools or an intercepting proxy such as Burp Suite to inspect the request and response. Do not assume that seeing the input in the response proves XSS: the browser's parsing context matters.

### Step 4: Check how special characters are handled

In an authorized test environment, use harmless test values to understand whether characters are encoded or interpreted as markup. For example, compare how the application handles angle brackets and quotation marks.

A value appearing as `&lt;` in an HTML response is generally being represented as text in an HTML text context. However, encoding must be appropriate to the exact context; a single observation does not establish that every output location is safe.

### Step 5: Validate safely

If the context suggests a possible injection, validate it with a minimal, non-destructive proof of concept in a test account or approved environment. Avoid payloads that access, transmit, modify, or delete real user data.

### Step 6: Document the finding

A useful vulnerability report should include:

- Affected endpoint and parameter.
- Required victim interaction.
- The exact input and relevant request/response evidence.
- The output context in which the value is reflected.
- A safe proof of concept.
- The security impact and any relevant prerequisites.
- A recommended remediation.

## 9. Preventing Reflected XSS

The primary defense is to ensure that untrusted data is treated as data, not executable browser content.

### 9.1 Context-aware output encoding

Encode untrusted values when inserting them into a response. The correct encoding depends on the destination context.

- **HTML text:** Encode characters such as `&`, `<`, and `>` so they are displayed as text.
- **HTML attributes:** Use quoted attributes and the appropriate attribute encoding. Avoid placing untrusted values into event-handler attributes.
- **JavaScript:** Prefer not to interpolate untrusted values into inline JavaScript. If unavoidable, use a well-designed serializer and the correct context-specific protections.
- **URLs:** Validate allowed URL schemes and encode URL components correctly. Do not assume HTML encoding alone makes a URL safe.

Use a mature framework or templating engine's automatic escaping features where possible. Do not disable escaping without a clear, reviewed reason.

### 9.2 Prefer safe DOM APIs

When working in client-side JavaScript, use APIs that insert text rather than parse it as HTML.

Safer:

```javascript
element.textContent = userInput;
```

Potentially unsafe with untrusted input:

```javascript
element.innerHTML = userInput;
```

If an application genuinely needs to accept and render user-authored HTML, use a reputable HTML sanitization library configured for the required subset of HTML. Sanitization is a specialized task; a hand-written blacklist is not sufficient.

### 9.3 Validate input, but do not rely on validation alone

Input validation is useful for enforcing expected formats and business rules. For example, a numeric product ID should be validated as a number.

However, validation does not replace output encoding. A search field may legitimately accept punctuation and other special characters. The application must still render that data safely.

### 9.4 Avoid dangerous insertion points

Review uses of APIs and patterns that parse strings as code or markup, including:

- `innerHTML` and `outerHTML`.
- `document.write()`.
- `insertAdjacentHTML()`.
- `eval()` and similar dynamic code execution.
- Framework escape hatches that explicitly render raw HTML.

These APIs are not automatically vulnerabilities in every use. They become dangerous when attacker-controlled data reaches them without appropriate safeguards.

### 9.5 Deploy Content Security Policy

A well-designed Content Security Policy can restrict which scripts the browser is allowed to execute and can reduce the impact of some XSS flaws. Prefer nonce- or hash-based policies and avoid broad allowances such as unrestricted inline scripts.

CSP is a defense-in-depth measure. It should not be treated as the primary fix for unsafe output handling.

### 9.6 Use security-focused testing

Include XSS checks in code review, security testing, and automated test suites. Test all relevant output contexts, not just the main search page. A shared rendering component or template may be used by several endpoints.

## 10. Common Misconceptions

**"If input validation exists, XSS is impossible."**

Not necessarily. Validation can be bypassed or may permit characters that are valid input but unsafe in a particular output context. Context-aware output encoding is still required.

**"Removing the `<script>` tag fixes XSS."**

No. Browsers can execute script through multiple HTML and JavaScript contexts. Blacklists that remove a few strings are fragile and can create a false sense of security.

**"Every reflected parameter is vulnerable."**

No. Reflection alone is not enough. The data must reach a browser-interpreted context in a way that allows an attacker to break out of the intended data context or otherwise cause executable content to be interpreted.

**"HttpOnly cookies prevent XSS."**

No. HttpOnly prevents JavaScript from reading the protected cookie, but injected script may still interact with the application through the victim's browser.

**"CSP fixes the vulnerability."**

CSP can reduce exploitability and impact, but the application should still encode output correctly and avoid unsafe DOM operations.

## 11. Reflected XSS Testing Checklist

Use this checklist during an authorized assessment:

- [ ] Identify endpoints that accept user-controlled input.
- [ ] Identify parameters and other request values that are reflected.
- [ ] Use a unique marker to trace input into the response.
- [ ] Determine the exact HTML, attribute, JavaScript, or URL context.
- [ ] Check whether output encoding is appropriate for that context.
- [ ] Review client-side code for unsafe DOM sinks.
- [ ] Validate suspected issues with a harmless proof of concept.
- [ ] Assess the impact without accessing or changing real user data.
- [ ] Capture reproducible request and response evidence.
- [ ] Recommend context-aware encoding or a safe rendering approach.
- [ ] Retest after remediation.

## 12. Conclusion

Reflected XSS is caused by an application taking attacker-controlled data from a request and returning it in a way that the browser interprets as active content. A seemingly ordinary feature, such as a search page that displays the submitted query, can become an attack vector if the value is inserted into HTML or another executable context without appropriate handling.

The most important lesson is that **untrusted input must remain data throughout the application's processing and rendering flow**. Use context-aware output encoding, safe DOM APIs, carefully configured sanitization when HTML is genuinely required, and CSP as an additional layer of defense.

Understanding the complete data flow—from the HTTP request, through server-side processing, into the response, and finally to browser interpretation—is the foundation of identifying and preventing reflected XSS.

## Further Reading

- [PortSwigger Web Security Academy: Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)
- [PortSwigger: Reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected)
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN: Cross-site scripting (XSS)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)
