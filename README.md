# Day 2 Notes – Internet & Web Fundamentals

> Topic: What actually happens when you hit Enter on a URL

Before today I always thought pressing Enter on a website just "loads" it instantly, but there's actually a whole chain of steps happening behind the scenes in a fraction of a second.

Basically 5 stages:

**DNS → TCP → TLS → HTTP → Render**

Each one has to finish before the next one starts.

---

## 1. DNS – Finding the Address

Computers don't understand names like `shorterloop.com`, they only work with numbers (IP addresses). DNS is like the phonebook of the internet — it converts the domain name into an IP address (e.g. `76.76.21.21`).

- It's a chain of lookups: browser cache → OS → router → ISP's resolver → root/authoritative servers.
- Once an address is resolved, it gets cached for some time (this is called **TTL**) so the next visit is faster.
- If there's no cache (cold lookup), it can take multiple round trips before even reaching the site — that's why it can feel slow sometimes.

Commands to try:

```
nslookup shorterloop.com
dig shorterloop.com +short
```

(name is for humans, IP is for machines)

**Extra point sir mentioned:** DNS mostly runs over UDP on port 53, not TCP — need to check why.

---

## 2. TCP – Opening a Reliable Connection

Once we have the IP, before any actual data is sent, the browser and server do a "three-way handshake" to agree to communicate using TCP.

```
CLIENT            SERVER
  | --- SYN ------> |
  | <-- SYN-ACK --- |
  | --- ACK ------> |
  connection open, data can flow now
```

- SYN → SYN-ACK → ACK — client says "let's talk", server replies "ok, you too?", client confirms "yes". Now the connection is open.
- Why not just send data directly? Because TCP guarantees delivery and correct order — lost packets are resent, out-of-order ones are reassembled.
- Downside: this handshake takes one full round trip before any real page data moves. So it's **latency** that hurts here, not bandwidth.

Basically: 3 steps, 1 round trip. And the farther the server, the more this delay is felt.

---

## 3. TLS / HTTPS – Making it Private

The connection is open but anyone on the network path could still read the data. TLS adds encryption — this is the reason the address bar shows `https` and a padlock instead of just `http`.

- There's a second handshake here too — client and server exchange certificates and agree on encryption keys before sending any real request.
- The certificate is what proves the server's identity — a trusted authority (CA) vouches that this really is `shorterloop.com` and not some fake site.
- Uses asymmetric encryption first (slow, public-key) to set up a fast shared key, then switches to symmetric encryption for actual traffic — best of both speed and security.

```
http://  → plain text, anyone can read it
https:// → encrypted, scrambled in transit
```

**Extra:** TLS 1.3 reduced the handshake to roughly one round trip, so newer TLS is both faster and more secure.

---

## 4. HTTP – The Request and Response

Now the real request actually goes out. HTTP is just structured text — a method, a path, and some headers. Server replies with a status code, headers, and the body (our HTML).

- Methods = what we want: `GET` (read), `POST` (create), `PUT` (update), `DELETE` (remove).
- Status codes = what happened: `200` ok, `301` moved, `404` not found, `500` server broke.
- Headers = metadata (content type, caching, cookies, auth tokens). Body = actual payload.

Example exchange:

```
GET /index.html HTTP/1.1
Host: shorterloop.com
Accept: text/html

HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 5120
```

Note to self: open DevTools → Network tab to actually see this happening live.

---

## 5. Render – Turning Code into Pixels

HTML arrives as plain text, and the browser has to run what's called the **critical rendering path** to actually show something on screen. This is why page speed is an engineering problem and not magic.

1. **Parse HTML** → builds the DOM tree (structure of every element)
2. **Parse CSS** → builds the CSSOM (style rules for those elements)
3. **Layout** → combines DOM + CSSOM, calculates position and size of every box
4. **Paint** → fills in the actual pixels (text, colors, images, borders)

Important point: heavy JavaScript can block this entire pipeline. So if a page "loads slow" it's usually a rendering problem, not a network problem.

---

## Client vs Server – The Core Mental Model

| Client (your browser) | Server (somewhere else, always on) |
|---|---|
| Sends requests for pages/data | Listens for incoming requests |
| Runs HTML, CSS, JavaScript | Runs backend code (e.g. Node.js) |
| Renders the visible page | Talks to the database |
| Cannot be trusted with secrets | Holds the actual secrets/truth |

---

## Why This Matters for the Course

- **Frontend (client)** — HTML, CSS, JS, Angular → Modules 1–2
- **Backend (server)** — Node.js, Express, REST APIs → Module 3
- **Database** — MySQL, MongoDB → Module 4
- **Connection** — HTTP, status codes, auth → runs through everything

---

## Quick Revision – Q&A from Class

### Warm-up

**Q: What does DNS do, in one sentence?**
A: Turns a human-readable domain name into the numeric IP address machines actually use.

**Q: Difference between http and https?**
A: https adds TLS encryption — data is scrambled in transit and server identity is verified.

**Q: What is a client and what is a server?**
A: Client (browser) requests; server listens, runs backend code, and responds with data.

**Q: What does a 404 mean?**
A: Server understood the request but couldn't find the resource at that path.

### Intermediate

**Q: Why is the TCP handshake 3 steps and not 2?**
A: Both sides need to confirm they can send AND receive. 2 steps would only confirm one direction.

**Q: Page loads slow but network is fast — why?**
A: Likely the render path — large/render-blocking CSS or JS stopping the browser from painting.

**Q: Difference between GET and POST?**
A: GET reads data (safe, repeatable); POST sends data to create/change something on the server.

**Q: Why can't we trust only client-side validation?**
A: User controls the client and can bypass it — server must re-validate since it holds the truth.

### Advanced

**Q: Why does DNS mostly use UDP instead of TCP?**
A: Lookups are small and frequent, UDP skips the handshake for speed. Falls back to TCP if reply is too big.

**Q: What does TTL on a DNS record control?**
A: How long resolvers can cache the answer before asking again. Low TTL = faster updates but more lookups.

**Q: How does TLS use both asymmetric and symmetric crypto?**
A: Asymmetric (public-key) crypto securely exchanges a shared key; symmetric crypto then encrypts the actual traffic (faster).

**Q: What is the critical rendering path?**
A: DOM + CSSOM → Layout → Paint. Optimizing this is how pages feel fast, independent of network speed.

### Challenge – full journey (for `https://shorterloop.com/login`)

1. DNS resolves the domain to an IP
2. TCP three-way handshake opens the connection
3. TLS handshake encrypts it + verifies the certificate
4. Browser sends an HTTP GET request
5. Server runs backend code, maybe hits the database
6. Server responds with HTML, CSS, JavaScript
7. Browser parses, lays out, paints (DOM → CSSOM → pixels)

---

## Task Given (Day 2)

Have to actually watch this happen using browser DevTools:

- [ ] Open DevTools (`F12` or right-click → Inspect) → Network tab
- [ ] Reload the page — every row = one request (HTML, CSS, JS, images). Check the status codes.
- [ ] Find at least one of each — a `200` status, the HTML document, a stylesheet, a script — and check their headers.

Shortcut to remember: `F12` → Network tab

---

## Takeaway

"Instant" was never really instant — there are 5 stages happening behind every single page load (DNS, TCP, TLS, HTTP, Render). Once you understand this pipeline, you can actually debug it, speed it up and build it yourself — that's the real difference between just using the web and being an engineer.

**Next class:** writing the actual HTML that goes through this whole pipeline.
