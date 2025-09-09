# Basic DNS Setup Project
https://roadmap.sh/projects/basic-dns
The goal of this project was to learn and practice the basics of DNS by setting up custom domains for two different environments: GitHub Pages and a cloud server running Nginx.

---

## Requirements
- A custom domain name (free domain via Freenom or DuckDNS in my case).
- Access to GitHub Pages for hosting a static site.
- A cloud server (Google Cloud VM) running Nginx to serve a static website.

---

## Task 1 – Custom Domain for GitHub Pages

1. **Created a static site with GitHub Pages**
   - Pushed a simple HTML project to a GitHub repository.
   - Enabled GitHub Pages in the repository settings.

2. **Configured a custom domain with Cloudflare**
   - Registered/added my domain in Cloudflare.
   - Updated DNS settings:
     - `CNAME` record pointing `www` → `username.github.io`
     - Optional root (`@`) domain pointing to GitHub’s IPs with `A` records.
   - Verified the setup in GitHub Pages settings by adding the custom domain.

3. **Result**
   - My GitHub Pages site is now accessible via my custom domain (instead of only `username.github.io`).

---

## Task 2 – Custom Domain for Cloud Server (VM)

1. **Set up Nginx on Google Cloud VM**
   - Connected via SSH:  
     ```bash
     gcloud compute ssh instance-name
     ```
   - Installed and started Nginx:  
     ```bash
     sudo apt update && sudo apt install -y nginx
     sudo systemctl enable nginx
     sudo systemctl start nginx
     ```
   - Verified service:  
     ```bash
     systemctl status nginx
     ```
   - Edited the default index page:  
     ```bash
     sudo nano /var/www/html/index.html
     ```
     Added a custom welcome page.

2. **Configured firewall to allow HTTP/HTTPS**
   - Enabled HTTP/HTTPS traffic for the VM in Google Cloud Console.
   - Verified access to the static site via the VM’s **external IP**.

3. **Set up DNS records in Cloudflare/DuckDNS**
   - Added a domain in Cloudflare (or DuckDNS for a free subdomain).
   - Created DNS records:
     - `A` record: `@` → external IP of the VM.
     - Optional `CNAME`: `www` → `@`.
   - Waited for propagation (usually a few minutes).

4. **Result**
   - My VM static site is now accessible via the custom domain instead of the raw external IP.

---

## Verification
- **GitHub Pages site** works with my custom domain.
- **Cloud VM site** (served by Nginx) is reachable via the custom domain.
- Used commands like `ping domain.com` and `dig domain.com` to confirm DNS resolution.

---

## Key Learnings
- How to register and manage a domain with Cloudflare/DuckDNS.
- How DNS records (`A`, `CNAME`) map domains to services.
- How to connect a domain to both GitHub Pages and a custom cloud server.
- How to deploy and expose a static site with Nginx on Google Cloud.

---

✅ With this project, I now have a solid understanding of setting up basic DNS records and attaching a custom domain to different hosting environments.
