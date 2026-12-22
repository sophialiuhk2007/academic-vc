# Academic VC

Verifiable credentials for **academic diplomas and club memberships**, built in 2023 with emali.io.
A school or club issues a tamper-evident digital credential. A student keeps it in a web wallet and
shares it with anyone who needs to check it, and that person can verify it without contacting the issuer.

This was my first verifiable-credentials project. Its successor, the
[VeriTrust Issuer Portal](https://github.com/sophialiuhk2007/credo-project-v2), generalizes it to any
credential type, adds selective disclosure and Apple Wallet support, and has a companion
[mobile wallet](https://github.com/sophialiuhk2007/veritrust-wallet).

## The three roles

| Portal | What it does |
|---|---|
| `issuer/` | Sign in, view issued credentials and issue new ones from a credential schema |
| `holder/` | Sign up, create a key from a seed phrase, receive credentials and share them on request |
| `verifier/` | Create credential requests against a schema and review what holders shared |

## Stack

Static HTML/CSS/JavaScript on the [SB Admin 2](https://github.com/StartBootstrap/startbootstrap-sb-admin-2)
Bootstrap theme (`vendor/`, `js/`), calling a hosted verifiable-credential REST backend.

## Running

No build step is needed. Serve the folder and open a portal:

```bash
python3 -m http.server 8000
# http://localhost:8000/holder/signin.html  (or issuer/, verifier/)
```

The hosted backend from 2023 may no longer be online.
