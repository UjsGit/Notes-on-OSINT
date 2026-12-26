# 🌐 Website & Domain OSINT

Website OSINT involves gathering and analyzing publicly available
information about a website, its domain, history, content and
associated organization.

A website can reveal considerably more information than what
is immediately visible on its homepage.

## ▶ Methodology & Mindset

Before jumping into tools, ask yourself:

- What is the purpose of this website?
- Who claims to operate it?
- How long has it supposedly been operating?
- Has the website always served the same purpose?
- Is there any independent evidence supporting its claims?

A few things to keep in mind:

- An old domain does not necessarily mean an old business.
- A newly registered domain does not automatically indicate fraud.
- A professional-looking website can still be misleading.
- HTTPS alone does not establish the legitimacy of a website.

> 💡 **Observation:**  
> Whenever you come across an unfamiliar website, try searching
> **ABOUT the website before searching THROUGH the website.**

---

## ▶ Understanding the URL

Consider the following URL:

`https://careers.example.com/jobs/internship?id=123`

| Component | Value |
|---|---|
| Protocol | https |
| Subdomain | careers |
| Registered Domain | example.com |
| Top-Level Domain | .com |
| Path | /jobs/internship |
| Query Parameter | id=123 |

### Misleading URLs

Pay particular attention to the actual registered domain.

| URL | Registered Domain |
|---|---|
| careers.example.com | example.com |
| example.com.careers.example.org | example.org |
| example-careers.com | example-careers.com |
| careers.example.org | example.org |

Also keep in mind that some domain suffixes consist of multiple
components, such as `.co.in`, `.ac.in` and `.co.uk`.

> 💡 **Observation:**  
> The presence of a company's name anywhere in a URL does not
> establish that the company owns or operates that website.

---

## ▶ Domain Registration & History

Use [ICANN Lookup](https://lookup.icann.org/) to check publicly
available domain registration information.

Information that may be available:

- Domain registration date
- Last updated date
- Expiration date
- Registrar
- Domain status
- Registrant information, if publicly available

RDAP (Registration Data Access Protocol) has replaced WHOIS
as the definitive source of registration data for generic
top-level domains as of January 2025.

### Domain Age vs Website Age

Domains can expire, change ownership, be resold or be repurposed.

Suppose a company claims to have been operating since 2012,
but its domain was registered in 2025.

This discrepancy is worth investigating. However, the company
may have undergone rebranding, changed its domain or established
its online presence much later.

> 💡 **Observation:**  
> A 15-year-old domain can host a business that started
> just a few months ago.

---

## ▶ Don't Ignore the Boring Pages

While investigating a website, pay attention to pages that
ordinary visitors frequently ignore.

- Privacy Policy
- Terms and Conditions
- Refund and Cancellation Policy
- Disclaimer
- Contact Us
- Careers and Press Releases
- Website Footer

These pages may reveal:

- Registered legal entity name
- Parent organization
- Previous brand names
- Business registration details
- Associated organizations

> 💡 **Observation:**  
> A company may operate under a popular brand name while its
> legal documents mention an entirely different registered
> company name.

---

## ▶ Reverse Searching Website Content

Reverse searching isn't limited to images.

Pick a distinctive sentence from the website's About Us page,
company description or promotional material and search for it
on Google within double quotes.

Example:

`"Providing innovative railway logistics solutions since 2008"`

You can also exclude the original website:

`"Providing innovative railway logistics solutions since 2008" -site:example.com`

This may help identify:

- Copied website content
- Previous company names
- Websites using identical templates
- Republished articles and press releases

> 💡 **Observation:**  
> An unusual sentence, grammatical error or spelling mistake
> can sometimes be a more useful search term than the
> company's name itself.

Refer to [Google Dorking](Google-Dorking.md) for more search operators.

---

## ▶ Historical Website Analysis

[Wayback Machine](https://web.archive.org/) is particularly useful
for viewing previously archived versions of a website.

Instead of checking only the oldest available snapshot,
compare snapshots across different years.

Things worth comparing:

- Website title, logo and branding
- Products and services
- Company name and contact details
- Social media links
- Business partnerships and achievements

Pay attention to sudden changes in the purpose of the website.

> 💡 **Observation:**  
> While browsing an archived website, always check the timestamp
> after opening another page.
>
> Opening a link from a 2018 snapshot does not necessarily mean
> that the resulting page was also captured in 2018.

The earliest available snapshot is also not necessarily the
date on which the website was launched.

---

## ▶ Finding Publication & Modification Dates

Sometimes an article or webpage does not prominently display
its publication date.

1. Open the webpage.
2. Press `Ctrl + U` to view the page source.
3. Press `Ctrl + F`.
4. Search for the following keywords individually.

| Keyword | Possible Information |
|---|---|
| `datePublished` | Original publication date |
| `dateModified` | Last modification date |
| `article:published_time` | Publication timestamp |
| `article:modified_time` | Modification timestamp |
| `author` | Author information |

These fields may be absent, automatically generated or inaccurate.

> 💡 **Observation:**  
> An article appearing to be recently published may actually
> be an older article that was recently updated.
>
> Also, the copyright year displayed in the footer should never
> be assumed to be the website's creation year.

---

## ▶ Canonical URLs

Sometimes the same article or content appears on multiple
URLs or websites.

A canonical URL indicates the publisher's preferred version
of that content.

- Open the webpage and press `Ctrl + U`.
- Search for `rel="canonical"` using `Ctrl + F`.

Example:

`<link rel="canonical" href="https://example.com/original-article">`

Useful while researching:

- Republished articles
- Syndicated news
- Duplicate webpages
- Alternative versions of an article

> 💡 **Observation:**  
> A canonical URL may lead you to the preferred version of
> an article. However, it does not independently establish
> original authorship.

---

## ▶ Reverse Searching Website Images

While verifying a company's claims, reverse-search images
displayed on its website.

Pay particular attention to:

- Office buildings and manufacturing facilities
- Product photographs
- Awards and certificates
- Event photographs
- Project portfolios

> 💡 **Observation:**  
> The use of stock photographs is common among legitimate
> businesses. What matters is whether the website presents
> those photographs as evidence of something it owns
> or has accomplished.

Refer to [Image OSINT](images.md) for reverse image search techniques.

---

## ▶ Reverse Verification of Claims

Suppose a website claims to be associated with a reputed
company, university or government organization.

Check whether the other organization acknowledges the
relationship as well.

For example, if a training institute claims to be an official
partner of Microsoft, look for:

- Microsoft's official partner directory
- Official announcements
- Independent references
- Historical records of the partnership

> 💡 **Observation:**  
> Anyone can display another organization's logo on their
> website. An acknowledgement from the other organization
> carries considerably more evidentiary value.

---

## ▶ Identifying Circular Reporting

While researching a company, you may come across several
articles supporting the same claim.

Check whether those articles:

- Use identical sentences
- Contain the same photographs
- Refer to a common press release
- Cite one another

> 💡 **Observation:**  
> Ten websites repeating the same press release still
> represent a single underlying source of information.

---

## ▶ Practical Use Case

### Verifying an Unfamiliar Internship Provider

Suppose you receive an internship opportunity from a company
claiming several years of experience, industry partnerships
and numerous achievements.

| Claim | How to Verify |
|---|---|
| Established in 2014 | Compare corporate records and historical website snapshots |
| Official industry partner | Check the claimed partner's official directory |
| Physical office | Compare published photographs with maps and business listings |
| Featured in newspapers | Locate original articles and check for sponsored content |
| Award-winning organization | Check the awarding organization's records |
| Original project portfolio | Reverse-search project photographs |

Classify your findings into three categories:

- **Verified** — Supported by credible evidence.
- **Contradicted** — Reliable evidence conflicts with the claim.
- **Unverified** — Insufficient evidence to reach a conclusion.

Remember that an unverified claim is not automatically a false claim.

---

## ▶ Useful Tools & Resources

| Tool | Purpose |
|---|---|
| [ICANN Lookup](https://lookup.icann.org/) | Domain registration information |
| [Wayback Machine](https://web.archive.org/) | Historical website snapshots |
| [Public Suffix List](https://publicsuffix.org/) | Understanding domain boundaries |
| [Google Lens](https://lens.google.com/) | Reverse image searching |
| [TinEye](https://tineye.com/) | Finding previously published images |
| [Google Advanced Search](https://www.google.com/advanced_search) | Refining search results |

---


> **A website tells you what its creator wants you to know.
> OSINT begins when you independently verify what you're being told.**
