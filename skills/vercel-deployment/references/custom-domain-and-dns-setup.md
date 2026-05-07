# Custom Domain and DNS Setup

Complete guide to connecting custom domains to Vercel deployments and configuring DNS records.

## Step 1: Add Domain in Vercel Dashboard

1. Go to https://vercel.com/dashboard
2. Select your project
3. Click "Settings" → "Domains"
4. Enter your domain name: `example.com`
5. Click "Add"

## Step 2: Configure DNS Records

### Option A: Apex Domain (example.com)

Add A record in your domain registrar:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | @ | 76.76.21.21 | 3600 |

### Option B: Subdomain (www.example.com)

Add CNAME record:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | www | cname.vercel-dns.com | 3600 |

### Best Practice: Setup Both

```
A      @     76.76.21.21
CNAME  www   cname.vercel-dns.com
```

This ensures both `example.com` and `www.example.com` work, with one redirecting to the other based on Vercel's preferred-domain setting.

## Step 3: Verify Domain

1. Wait 5-10 minutes for DNS propagation
2. Vercel automatically detects changes
3. SSL certificate issued automatically (5-60 minutes)
4. Green lock icon appears when ready

## DNS Propagation Time

- **Minimum:** 5 minutes
- **Average:** 1-4 hours
- **Maximum:** 24-48 hours
- Check status: https://dnschecker.org

## Common DNS Registrars - Quick Reference

| Registrar | DNS Management Path |
|-----------|---------------------|
| GoDaddy | My Products → DNS → Manage Zones |
| Namecheap | Domain List → Manage → Advanced DNS |
| Cloudflare | DNS → Records |
| Google Domains | DNS → Manage custom records |
| Vietnam (Mat Bao, P.A) | Quản lý DNS / Cấu hình bản ghi |

## Nameserver Approach (Alternative)

If you want Vercel to manage all DNS records, point nameservers to Vercel:

```
ns1.vercel-dns.com
ns2.vercel-dns.com
```

**Trade-off:** Easier setup, but you lose ability to use domain registrar's DNS for email (MX records) without re-adding them in Vercel.

## SSL Certificate Notes

- Issued automatically via Let's Encrypt
- Auto-renewed every 90 days
- No manual configuration needed
- Wildcard certificates supported on paid plans

## Checking DNS Status

```bash
# Check A record
nslookup example.com

# Check CNAME
nslookup www.example.com

# Trace DNS resolution
dig example.com +trace
```

## Troubleshooting DNS Issues

### Domain Shows "Invalid Configuration"

**Cause:** DNS records don't match Vercel's expected values
**Fix:** Verify A record points to `76.76.21.21` and CNAME to `cname.vercel-dns.com`

### SSL Certificate Stuck on "Issuing"

**Cause:** DNS not yet propagated, or CAA record blocking Let's Encrypt
**Fix:**
- Wait up to 24 hours for propagation
- If a CAA record exists, add `letsencrypt.org` as authorized

### "Site Can't Be Reached" After DNS Setup

**Cause:** Cached DNS on local machine
**Fix:**
- Windows: `ipconfig /flushdns`
- Mac: `sudo dscacheutil -flushcache`
- Try a different network or mobile hotspot to bypass cache
