# Tenant hosting domains

Tenant hosting uses the owner-scoped domain record from AI.md PART 36. One
DNS TXT proof establishes ownership for every use; web, hosted mail, and
authoritative DNS keep separate activation and settings. Hosting, mail, DNS,
and custom web pages never issue a second proof for the same owner and name.
The server does not accept HTTP-file or email ownership proofs.

## Claim and verify a domain

Open the tenant's **Domains** page, enter the domain, and submit the form. The
page displays the issued token and the TXT record name. Publish the token as a
TXT value at `_verify.<domain>`, then choose **Verify domain**. Verification
checks the record with a DNS TXT lookup and compares the value to the issued
token. A missing record or a mismatched token leaves the claim unverified.

The API uses the corresponding tenant route:

- `POST /api/{api_version}/users/hosting/domains` with `{"domain":"example.com"}`
- `POST /api/{api_version}/users/hosting/domains/{domain}/verify`
- `DELETE /api/{api_version}/users/hosting/domains/{domain}?confirm=true`

The organization equivalents are under
`/api/{api_version}/orgs/{slug}/hosting/domains`. Domain claim requests do not
include a verification method; TXT is the only supported proof method.

The ownership TXT record proves control of the domain. It does not route web
traffic or create a mail domain or DNS zone. Configure each use separately
after verification. Switching web use off does not affect mail or DNS. A
shared ownership record cannot be released while sites, DNS zones, mail
domains, or applications still use it.
