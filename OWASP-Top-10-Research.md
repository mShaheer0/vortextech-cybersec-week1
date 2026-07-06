# OWASP Top 10 Vulnerabilities — Research Notes

**Cyber Security Internship Track — Week 1 Task**
**Author:** [Your Name]
**Date:** July 2026

## Why I picked these 5

OWASP just released the **Top 10:2025** list (the 2021 version finally got retired after four years), so I decided to research off the current list instead of the older 2021 one — figured it's more useful to actually know what's considered "current" right now. Out of the ten categories, I picked the five that I either kept hearing about in security news or that just sounded the most interesting to actually dig into:

1. Broken Access Control (A01:2025)
2. Security Misconfiguration (A02:2025)
3. Injection (A05:2025)
4. Authentication Failures (A07:2025)
5. Software Supply Chain Failures (A03:2025)

For each one below I've written what it actually means, how someone would abuse it, a real breach that happened because of it, and how developers can stop it from happening in the first place.

---

## 1. Broken Access Control (A01:2025)

### What it actually is
Basically, this is what happens when an app doesn't properly check whether the person asking for something is *actually allowed* to see or touch it. Every app has rules like "only admins can see the admin panel" or "you can only view your own invoices, not everyone else's." Broken access control is when those rules exist on paper but aren't actually enforced by the code, so a regular user (or even someone not logged in at all) can sneak past them.

This is currently the #1 vulnerability on the whole list, and it's held that spot for a few years running now. It's also the category that swallowed up an older one called SSRF (Server-Side Request Forgery), since OWASP decided SSRF is really just a fancy flavor of an access control failure at the root.

### How an attacker could exploit it
The classic version of this is called **IDOR** (Insecure Direct Object Reference). Say you're logged into an online banking site and your account statement lives at:

```
https://bank.com/statements?id=1042
```

If the app doesn't check that statement #1042 actually belongs to you, an attacker can just change the number in the URL — `id=1043`, `id=1044`, and so on — and start pulling up other people's statements. No hacking tools needed, just a browser and a bit of curiosity. The same idea applies to APIs: an attacker can call an admin-only endpoint directly (skipping the UI that normally hides it) if the server doesn't double-check permissions on its own end.

### Real-world example
In 2021, a huge trove of data tied to roughly 533 million Facebook users (phone numbers, full names, locations, some email addresses) ended up circulating on a hacking forum for free. The data had originally been pulled years earlier by abusing a contact-import feature that let anyone query Facebook's systems using phone numbers in bulk, without Facebook properly limiting or verifying who was allowed to do that at scale. It's a good example of access control failing not through some dramatic hack, but through a feature that just wasn't locked down enough for how much data it could expose.

### How developers can prevent it
- **Deny by default.** Don't build a system that lets everything through unless specifically blocked — do it the other way around: block everything unless explicitly allowed.
- **Check permissions on the server, every single time**, not just in the app's front-end. The front-end can be bypassed entirely by anyone using dev tools or a tool like Postman.
- Use indirect references (like random tokens) instead of predictable database IDs in URLs, so guessing `id=1043` doesn't get you anywhere useful.

---

## 2. Security Misconfiguration (A02:2025)

### What it actually is
This one isn't really about a specific bug in the code — it's about a system, server, or cloud service being set up carelessly. Think default admin passwords nobody changed, cloud storage buckets left open to the public internet, overly detailed error messages that leak internal file paths, or unnecessary features/ports left switched on. It jumped from #5 to #2 on the newest list, mostly because so much infrastructure is now automated through cloud platforms — one wrong setting in a template can get copy-pasted across an entire company's infrastructure in seconds.

### How an attacker could exploit it
A lot of the time, attackers don't even need to "hack" anything in the traditional sense — they just look for the door someone left unlocked. A common approach is scanning the internet for cloud storage buckets (like Amazon S3) that have public read/write access accidentally turned on, then just browsing through the files sitting inside. Another common one is hitting a server with a request designed to trigger an error, then reading the resulting stack trace to learn exactly what software versions and file structure the server is running, which tells the attacker exactly which known exploits to try next.

### Real-world example
The 2019 **Capital One** breach is probably the textbook case here. A former Amazon Web Services employee found that Capital One's web application firewall in their AWS environment had been misconfigured with far more permissions than it needed. She used a related technique to trick that firewall into handing over temporary cloud credentials, then used those credentials to list and download data from over 700 storage buckets — around 106 million customer records, including credit scores, bank account numbers, and Social Security numbers. Capital One ended up paying an $80 million fine to regulators, on top of a $190 million class-action settlement. The root problem wasn't a genius hack; it was a permission setting that should never have been that permissive in the first place.

### How developers can prevent it
- Regularly audit cloud storage, servers, and firewall rules — don't just set them up once and forget about them.
- Turn off features, sample apps, and default accounts that aren't actually being used.
- Make sure error messages shown to users are generic ("Something went wrong") while the detailed technical errors only get logged internally, never displayed to the public.

---

## 3. Injection (A05:2025)

### What it actually is
Injection happens when an app takes input from a user and passes it straight into a command or database query without properly checking it first. If the app trusts that input completely, an attacker can type in something that isn't really "data" at all — it's actual code or commands — and the system will run it as if it were meant to be there. SQL Injection (targeting databases) is the most famous type, but the same idea applies to other interpreters too, like OS commands or LDAP queries.

It's slipped from #3 to #5 on the newest list, mainly because parameterized queries and modern frameworks have made it a lot harder to mess this one up by accident — but it's still very much alive, especially in older or poorly maintained systems.

### How an attacker could exploit it
Imagine a login form that builds a database query like this behind the scenes:

```
SELECT * FROM users WHERE username = 'INPUT' AND password = 'INPUT'
```

If the app just drops whatever you type straight into that string, an attacker could type this into the username box:

```
' OR '1'='1
```

Since `'1'='1'` is always true, the query effectively becomes "log me in as literally anyone," and depending on how the code is written, it might just let the attacker straight into the first account in the database — often the admin. That's the simplest version; more advanced injection can be used to pull entire tables of data out of a database or even delete them.

### Real-world example
The **2015 TalkTalk breach** in the UK is a great (if painful) example. Attackers found a SQL injection flaw in old web pages that TalkTalk had inherited from a company it acquired years earlier, and which nobody had gotten around to properly securing. Investigators later found that TalkTalk had actually been hit by the *same kind* of SQL injection attack twice before, in July and September of that year, but nobody noticed because the pages weren't being monitored. The final attack exposed personal details for close to 157,000 customers, including bank account numbers and sort codes for over 15,000 of them, and UK regulators fined the company £400,000 for failing to apply a security fix that had been publicly known for three years.

### How developers can prevent it
- Use **parameterized queries / prepared statements** instead of building SQL by gluing strings together. This is the single most effective fix — it tells the database "this is data, not a command," no matter what the user types.
- Validate and sanitize all user input on the server side, never trust input just because the front-end already checked it.
- Keep an inventory of every page and API endpoint your company runs — you can't patch what you've forgotten exists, which was literally TalkTalk's problem.

---

## 4. Authentication Failures (A07:2025)

### What it actually is
This category covers anything that makes it easier for an attacker to pretend to be someone they're not — weak password rules, no protection against repeated login attempts, poorly implemented multi-factor authentication (MFA), or session tokens that don't expire properly. It used to be called "Broken Authentication" and then "Identification and Authentication Failures" in earlier lists, but the core idea hasn't changed: if a system can't reliably confirm *who* is logging in, nothing else it protects really matters.

### How an attacker could exploit it
The most common real-world technique right now is **credential stuffing**. Attackers take huge lists of usernames and passwords leaked from *other*, unrelated breaches (these lists circulate widely online) and automatically try them against a completely different website, betting that plenty of people reuse the same password everywhere. If a site doesn't lock accounts after repeated failed logins, or doesn't require MFA, this kind of automated attack can quietly succeed on thousands of accounts without the attacker ever "hacking" anything technical — they're just recycling passwords people already gave away somewhere else.

### Real-world example
In late 2023, the genetics company **23andMe** disclosed that attackers had used credential stuffing to break into a small number of accounts that had reused passwords from other breached sites. But because 23andMe's "DNA Relatives" feature let logged-in users see profile information about their genetic relatives, the attackers didn't just get those few accounts — they were able to scrape data connected to roughly 6.9 million users total, since each compromised account exposed a web of relatives' information too. The company was heavily criticized for not enforcing MFA by default at the time, which could have stopped the credential-stuffing attempts from working in the first place.

### How developers can prevent it
- Require (or at least strongly push) **multi-factor authentication** on every account, not just admin ones.
- Rate-limit or temporarily lock accounts after repeated failed login attempts, so automated password-guessing tools can't just run forever.
- Check new passwords against lists of known breached/weak passwords at signup, instead of only enforcing arbitrary rules like "must contain a symbol."

---

## 5. Software Supply Chain Failures (A03:2025)

### What it actually is
Modern apps are basically built like sandwiches — a thin layer of your own code stacked on top of dozens (sometimes hundreds) of third-party libraries, open-source packages, and build tools you didn't write yourself. This category covers what happens when something goes wrong *anywhere* in that chain — a compromised open-source package, a hacked build server, a malicious update pushed through a legitimate software vendor — before it ever reaches your own code. It's a brand-new category for 2025, expanding an older, narrower one that just covered "using outdated software libraries." Interestingly, even though it's brand new to the Top 10 in this form, data shows it already has the *highest* incidence rate of any category on the whole list.

### How an attacker could exploit it
Rather than attacking one company directly, an attacker targets something that company already trusts and installs voluntarily — like a popular open-source package, or a vendor's official software updater. If the attacker manages to sneak malicious code into that shared component (say, by compromising the maintainer's account or the build pipeline that packages the software), then every single company that installs or updates that component automatically pulls in the malicious code too, often without any obvious red flags, because the update looks completely legitimate and even carries the vendor's normal digital signature.

### Real-world example
The **SolarWinds breach**, discovered in December 2020, is the case study everyone in security points to for this one. Attackers compromised SolarWinds' build system and slipped malicious code into a routine software update for its Orion network-monitoring product. Because the update was signed and distributed through SolarWinds' own official channels, roughly 18,000 organizations downloaded and installed it, believing it was a normal patch — including several U.S. government agencies and large private companies. The attackers then used that foothold to quietly move into a much smaller number of high-value targets. What made it so damaging wasn't a flashy exploit; it was that literally nobody had a reason to distrust an update coming from their own trusted vendor.

### How developers can prevent it
- Maintain a **Software Bill of Materials (SBOM)** — basically an ingredients list of every third-party component your app depends on, so you actually know what you're running.
- Use dependency-scanning tools to get alerted automatically when a library you use has a known vulnerability, instead of finding out after something goes wrong.
- Verify the integrity of updates and packages (checksums, signatures) rather than blindly trusting anything that shows up through an automatic update channel.

---

## Personal Reflection

Honestly, the one that surprised me most was **Software Supply Chain Failures**. Before this research, I assumed most breaches came down to a developer somewhere writing sloppy code, but SolarWinds showed me that an attacker doesn't even need to touch *your* systems directly — they can go after something you trust completely, like a vendor's signed software update, and ride right through your front door disguised as routine maintenance. It's kind of unsettling that being careful with your own code isn't enough anymore; you also have to worry about the security habits of every third-party tool and library you depend on, most of which you'll never personally audit.
