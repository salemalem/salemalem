
# 👋 Hi, I'm **Shyngys Shynbolatov**

### 🛡️ Blockchain Developer • Founder of **BlockHacks.io** • Creator of **NPMScan.com**

### 🌍 Digital Nomad from Kazakhstan

---

## 🚀 What I Do

* **Smart Contract Audits** at [BlockHacks.io](https://blockhacks.io)
* **Supply-chain security** for npm ecosystem → [NPMScan.com](https://npmscan.com)
* Build full-stack products with **TypeScript, Solidity, Rust, Python, Next.js, Postgres**
* Travel the world while coding ✈️

---

## 🔐 Security Advisories

Vulnerabilities I found and reported, published as GitHub Security Advisories with credit:

| Advisory | CVE | Package | Severity | Issue |
| --- | --- | --- | --- | --- |
| [GHSA-pwhr-8gqc-p6cc](https://github.com/Rotorsoft/act-root/security/advisories/GHSA-pwhr-8gqc-p6cc) | Coming soon | [`@rotorsoft/act-http`](https://www.npmjs.com/package/@rotorsoft/act-http) <= 2.5.18 (fixed in 2.5.19) | High | The webhook receiver buffers the whole request body with no size limit before checking the signature, so an unauthenticated client can exhaust server memory (uncontrolled resource consumption) |
| [GHSA-mv9m-p87g-vc57](https://github.com/graphql/graphql-http/security/advisories/GHSA-mv9m-p87g-vc57) | Coming soon | [`graphql-http`](https://www.npmjs.com/package/graphql-http) 1.7.0 to 1.23.1 (fixed in 1.23.2) | High | Every built-in adapter reads the request body with no size limit, so one unauthenticated POST with an endless body crashes the Node process with a heap out-of-memory abort (uncontrolled resource consumption) |
| [GHSA-f2r7-rp6p-m9jw](https://github.com/streaming-video-technology-alliance/common-media-library/security/advisories/GHSA-f2r7-rp6p-m9jw) | Coming soon | [`@svta/cml-id3`](https://www.npmjs.com/package/@svta/cml-id3) 0.19.0 to 1.0.10 (fixed in 1.0.11) | High | A 10-byte ID3 tag blocks the thread for about 2 seconds in `getId3Frames()` (uncontrolled resource consumption) |
| [GHSA-m8pj-hcr5-j2gc](https://github.com/yasudacloud/strapi-plugin-sso/security/advisories/GHSA-m8pj-hcr5-j2gc) | Coming soon | [`strapi-plugin-sso`](https://www.npmjs.com/package/strapi-plugin-sso) <= 1.0.9 (fixed in 1.0.10) | High | OIDC, Google and Azure AD sign-in logs the caller in as an existing admin matched by unverified email |
| [GHSA-wq32-jg9g-6w5g](https://github.com/MONOGRID/gainmap-js/security/advisories/GHSA-wq32-jg9g-6w5g) | Coming soon | [`@monogrid/gainmap-js`](https://www.npmjs.com/package/@monogrid/gainmap-js) <= 3.7.4 (fixed in 3.7.5) | High | A 10-byte input hangs `extractXMP()` (uncontrolled resource consumption) |
| [GHSA-mmmf-62v6-9v95](https://github.com/opentypejs/opentype.js/security/advisories/GHSA-mmmf-62v6-9v95) | Coming soon | [`opentype.js`](https://www.npmjs.com/package/opentype.js) <= 2.0.0 (fixed in 2.0.1) | High | A 64-byte WOFF font makes the parser allocate ~3 GB (spoofed table `origLength`, uncontrolled memory allocation) |
| [GHSA-2qhq-466j-6xf6](https://github.com/honojs/node-server/security/advisories/GHSA-2qhq-466j-6xf6) | Coming soon | [`@hono/node-server`](https://www.npmjs.com/package/@hono/node-server) <= 2.1.12 (fixed in 2.1.13) | Medium | Percent-encoded dot segments (`%2e%2e/`) in the request path are decoded and resolved, so a path allowlist at a reverse proxy can be bypassed (access-control bypass) |
| [GHSA-5c2q-v5mr-xv2r](https://github.com/C2FO/fast-csv/security/advisories/GHSA-5c2q-v5mr-xv2r) | N/A | [`@fast-csv/parse`](https://www.npmjs.com/package/@fast-csv/parse) <= 5.0.8 (fixed in 5.0.9) | High | A single unterminated CSV record (no row delimiter) is re-scanned from the start on every incoming chunk, so ~8 MB on one line burns ~14 s of CPU (quadratic parsing, uncontrolled resource consumption) |
| [GHSA-92g6-c654-q8xx](https://github.com/paoloricciuti/tmcp/security/advisories/GHSA-92g6-c654-q8xx) | Coming soon | [`@tmcp/transport-http`](https://www.npmjs.com/package/@tmcp/transport-http) <= 0.9.2 (fixed in 0.9.3) | High | The HTTP transport buffers the whole request body into memory before authentication with no size limit, so an unauthenticated client can exhaust server memory (uncontrolled resource consumption) |

---

## 🌐 Connect

[Twitter](https://twitter.com/block_hacks) •
[LinkedIn](https://linkedin.com/in/shyngys-shynbolatov/) •
[Instagram](https://instagram.com/block.hacks) •
[YouTube](https://www.youtube.com/channel/UCaf-ka-h_8K_HpIxEzSY7oA) •
[Discord](https://discord.gg/kPZb7KydQz)

---

## 🧰 Tech Stack (Short Version)

**Languages:** TypeScript, Python, Solidity, Rust
**Frontend:** React, Next.js, Svelte
**Backend:** Node.js, NestJS, PostgreSQL, Redis
**DevOps:** Docker, Kubernetes, Nginx
**Blockchain:** EVM, Solana, zkSync, Web3.js, ethers.js

---

## 📊 GitHub Stats

(These now work without broken images)

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=salemalem\&show_icons=true\&theme=tokyonight\&hide_border=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=salemalem\&layout=compact\&theme=tokyonight\&hide_border=true)

![Streak](https://streak-stats.demolab.com/?user=salemalem&theme=tokyonight&hide_border=true)

---

## 🏆 Quick Facts

* Originally from **Kazakhstan** 🇰🇿
* Building tools used by thousands of developers
* Travel + code lifestyle
* Obsessed with security, automation, scraping, and scaling systems

