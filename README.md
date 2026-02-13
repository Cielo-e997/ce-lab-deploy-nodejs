# CE Lab Deploy Node.js

## 1️⃣ Application

- Created Node.js app in `/home/ec2-user/ce-lab-deploy-nodejs`
- Main file: `index.js`
- App runs on port `8080`
- Verified in browser: shows JSON with `message`, `hostname`, `uptime`, `environment`

## 2️⃣ Deployment Script

- Script: `deploy.sh`
- Commands included:
  ```bash
  git pull
  npm install
  pm2 restart myapp
  ```
- Verified app restarts correctly with PM2

## 3️⃣ PM2 Configuration

- App managed with PM2
- Verified with:
  ```bash
  pm2 list
  ```
- Status: `online`
- Example screenshot: `screenshots/01-app-running-nodejs.png`

## 4️⃣ Nginx Proxy

- Config file: `/etc/nginx/nginx.conf` (or included `default.conf`)
- Proxy setup to forward HTTP requests from port 80 to 8080
- Verified by opening server IP in browser
- Example screenshot: `screenshots/02-nginx-proxy.png`

## 5️⃣ Health Check

- Tested endpoint: `http://<EC2_PUBLIC_IP>`
- App responds correctly with JSON
- Example screenshot: `screenshots/03-health-check.png`

## 6️⃣ Notes

- All files included in GitHub repo:
  - `index.js`
  - `package.json` & `package-lock.json`
  - `deploy.sh`
  - Nginx configuration
  - PM2 configuration
  - Screenshots
