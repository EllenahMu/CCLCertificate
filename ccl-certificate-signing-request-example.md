# CCL Certificate Signing Request Example

## Certificate Details

| Field | Value |
|---|---|
| Country (`C`) | `GB` |
| Locality (`L`) | `London` |
| Organization (`O`) | `cchs.net` |
| Common Name (`CN`) | `ccldigitalassistantpoc.cc.ad.cchs.net` |

## Generate Private Key and CSR

```bash
openssl req -newkey rsa:2048 -keyout ccldigitalassistantpoc.key -out ccldigitalassistantpoc.csr -nodes \
  -subj "/C=GB/L=London/O=cchs.net/CN=ccldigitalassistantpoc.cc.ad.cchs.net"
```

## Output Files

| File | Purpose |
|---|---|
| `ccldigitalassistantpoc.key` | Private key — keep on the workstation, do not share |
| `ccldigitalassistantpoc.csr` | Send this to your CA for signing |

## Verify the CSR

```bash
openssl req -text -noout -in ccldigitalassistantpoc.csr
```

---

## Submitting the CSR to the Signing Authority

The CN (`ccldigitalassistantpoc.cc.ad.cchs.net`) is on an internal Active Directory domain (`ad.cchs.net`), so the signing authority is most likely an internal **Active Directory Certificate Services (AD CS)** CA managed by your organisation's IT/PKI team.

### Option A — Submit via the AD CS Web Enrollment Portal

This is the most common method for internal AD-joined environments.

1. From a browser on the workstation (or any machine that can reach the CA), navigate to the CA web enrollment portal. The URL is typically:

   ```
   http://<ca-server-hostname>/certsrv
   ```

   Ask your IT/PKI team for the correct CA hostname if you do not know it.

2. Click **Request a certificate**.
3. Click **Advanced certificate request**.
4. Click **Submit a certificate request by using a base-64-encoded CMC or PKCS #10 file**.
5. Open the CSR file and copy its full contents (including the `-----BEGIN CERTIFICATE REQUEST-----` and `-----END CERTIFICATE REQUEST-----` lines):

   ```bash
   cat ccldigitalassistantpoc.csr
   ```

6. Paste the contents into the **Saved Request** text box.
7. Select the appropriate **Certificate Template** (e.g. `Web Server`, `Computer`, or a custom template defined by your PKI team).
8. Click **Submit**.
9. If the CA is configured for automatic approval, you will be offered the certificate immediately — download it in **Base 64 encoded** format and save it as `ccldigitalassistantpoc.crt`.
10. If the CA requires administrator approval, note the **Request ID** given and contact your PKI team to approve it. Once approved, return to the portal and use **View the status of a pending certificate request** to download it.

### Option B — Submit via certreq (command line, Windows CA)

If you have access to a Windows machine with the `certreq` tool and line-of-sight to the CA:

```cmd
certreq -submit -config "<CA-SERVER>\<CA-NAME>" ccldigitalassistantpoc.csr ccldigitalassistantpoc.crt
```

Replace `<CA-SERVER>` and `<CA-NAME>` with the values provided by your PKI team.

### Option C — Email / Ticket submission

If neither of the above is available, send the `.csr` file to your IT/PKI team via your organisation's service desk or ticketing system. Include:

- The CSR file (`ccldigitalassistantpoc.csr`) as an attachment
- The intended purpose of the certificate (e.g. web server, client auth)
- The required validity period (e.g. 1 year, 2 years)
- The hostname the certificate will be used on: `ccldigitalassistantpoc.cc.ad.cchs.net`

The PKI team will return a signed certificate file (typically a `.crt` or `.cer` file) and may also provide the CA chain/intermediate certificate(s).

---

## Installing the Signed Certificate on the Workstation

Once you receive the signed certificate back from the CA, you will have:

| File | Description |
|---|---|
| `ccldigitalassistantpoc.crt` | Your signed certificate |
| `ccldigitalassistantpoc.key` | Your private key (already on the workstation) |
| `ca-chain.crt` *(optional)* | Intermediate/root CA certificate(s) — may be provided separately |

### Step 1 — Verify the certificate matches your private key

Before installing, confirm the certificate and private key are a matched pair. The modulus values must match:

```bash
openssl x509 -noout -modulus -in ccldigitalassistantpoc.crt | md5sum
openssl rsa  -noout -modulus -in ccldigitalassistantpoc.key | md5sum
```

Both commands must produce the **same MD5 hash**. If they differ, the certificate does not match your key.

### Step 2 — Install into the system certificate store (Linux)

This makes the certificate trusted system-wide.

```bash
cp ccldigitalassistantpoc.crt /usr/local/share/ca-certificates/ccldigitalassistantpoc.crt
```

If a CA chain file was provided, copy it as well:

```bash
cp ca-chain.crt /usr/local/share/ca-certificates/cchs-ca-chain.crt
```

Rebuild the system trust store:

```bash
update-ca-certificates
```

Verify the certificate is now trusted:

```bash
openssl verify -CAfile /etc/ssl/certs/ca-certificates.crt ccldigitalassistantpoc.crt
```

A successful result shows: `ccldigitalassistantpoc.crt: OK`

### Step 3 — Install for a specific application (if applicable)

If the certificate is being used by a specific service rather than system-wide, place the files in that service's expected location and update its configuration.

#### nginx

```bash
cp ccldigitalassistantpoc.crt /etc/nginx/ssl/ccldigitalassistantpoc.crt
cp ccldigitalassistantpoc.key /etc/nginx/ssl/ccldigitalassistantpoc.key
```

In the nginx server block:

```nginx
ssl_certificate     /etc/nginx/ssl/ccldigitalassistantpoc.crt;
ssl_certificate_key /etc/nginx/ssl/ccldigitalassistantpoc.key;
```

#### Apache

```bash
cp ccldigitalassistantpoc.crt /etc/ssl/certs/ccldigitalassistantpoc.crt
cp ccldigitalassistantpoc.key /etc/ssl/private/ccldigitalassistantpoc.key
```

In the Apache virtual host:

```apache
SSLCertificateFile    /etc/ssl/certs/ccldigitalassistantpoc.crt
SSLCertificateKeyFile /etc/ssl/private/ccldigitalassistantpoc.key
```

### Step 4 — Secure the private key file permissions

The private key must only be readable by root (or the service account that owns the application):

```bash
chmod 600 ccldigitalassistantpoc.key
chown root:root ccldigitalassistantpoc.key
```

### Step 5 — Confirm the installed certificate

Inspect the final installed certificate to confirm the CN, validity dates, and issuer are correct:

```bash
openssl x509 -in ccldigitalassistantpoc.crt -text -noout | grep -E "Subject:|Issuer:|Not Before:|Not After :"
```

---

## File Summary

| File | Location | Notes |
|---|---|---|
| `ccldigitalassistantpoc.key` | Secure location on workstation | Never share or transfer off the workstation |
| `ccldigitalassistantpoc.csr` | Can be discarded after signing | No longer needed once certificate is issued |
| `ccldigitalassistantpoc.crt` | `/usr/local/share/ca-certificates/` or app config dir | Signed certificate from CA |
| `ca-chain.crt` | `/usr/local/share/ca-certificates/` | CA intermediate/root chain (if provided) |
