## **Overview**  
Vaultify is designed to be fully **self-hosted**, giving users complete control over their data. This guide walks through setting up Vaultify on a local machine or a private server, ensuring **maximum privacy, security, and flexibility**.  

---

## **1. Prerequisites**  
Before setting up Vaultify for self-hosting, ensure you have the following:  

### 🔹 **System Requirements**  
- **Operating System**: Linux (Ubuntu, Debian, Arch), Windows 10/11, macOS  
- **RAM**: Minimum **2GB** (4GB+ recommended for high-load use)  
- **Storage**: At least **500MB** free space  
- **CPU**: 64-bit processor  

### 🔹 **Required Software**  
- **Node.js (LTS version)** – Used for running Vaultify’s backend  
- **Git** – For pulling the latest Vaultify repository  
- **MongoDB or SQLite** (Optional) – For storing encrypted vault data if using a database  
- **Docker** (Optional) – For containerized deployment  

---

## **2. Cloning the Vaultify Repository**  
To get started, clone the Vaultify GitHub repository to your local machine or server.  

```sh
git clone https://github.com/YourGitHubUser/Vaultify.git
cd Vaultify
```

Ensure that you are in the Vaultify project directory before proceeding.  

---

## **3. Configuring the Environment**  
Vaultify requires environment variables to function correctly. A sample configuration file (`.env.example`) is provided.  

### 🔹 **Setting Up the .env File**  
1. Copy the example environment file:  

   ```sh
   cp .env.example .env
   ```

2. Open the `.env` file in a text editor:  

   ```sh
   nano .env
   ```

3. Modify the following variables as needed:  

   ```env
   PORT=3000
   DATABASE_URL="mongodb://localhost:27017/vaultify"
   SESSION_SECRET="your-secure-random-string"
   ENCRYPTION_KEY="your-unique-encryption-key"
   ```

4. Save the file and exit.  

🔹 *If you prefer SQLite, update the `DATABASE_URL` accordingly.*  

---

## **4. Installing Dependencies**  
Vaultify relies on several dependencies that must be installed before running the application.  

Run the following command to install them:  

```sh
npm install
```

This will install all required packages specified in `package.json`.  

---

## **5. Running Vaultify Locally**  
Once dependencies are installed, start the Vaultify server using:  

```sh
npm start
```

If running in development mode (with hot-reloading enabled):  

```sh
npm run dev
```

The application will now be accessible at:  
📍 `http://localhost:3000`  

---

## **6. Running Vaultify as a Background Service (Linux Only)**  
For a more stable deployment, you can run Vaultify as a system service.  

1. Create a systemd service file:  

   ```sh
   sudo nano /etc/systemd/system/vaultify.service
   ```

2. Add the following configuration:  

   ```ini
   [Unit]
   Description=Vaultify Password Manager
   After=network.target

   [Service]
   ExecStart=/usr/bin/node /path/to/Vaultify/server.js
   WorkingDirectory=/path/to/Vaultify
   Restart=always
   User=yourusername
   Environment=NODE_ENV=production

   [Install]
   WantedBy=multi-user.target
   ```

3. Save and enable the service:  

   ```sh
   sudo systemctl enable vaultify
   sudo systemctl start vaultify
   ```

🔹 *Vaultify will now restart automatically on reboot.*  

---

## **7. Setting Up Reverse Proxy with Nginx (Optional, Recommended for Public Hosting)**  
If you are hosting Vaultify on a server, it is recommended to use an **Nginx reverse proxy** for improved security and performance.  

1. Install Nginx:  

   ```sh
   sudo apt install nginx -y
   ```

2. Create a new Nginx configuration:  

   ```sh
   sudo nano /etc/nginx/sites-available/vaultify
   ```

3. Add the following configuration:  

   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://localhost:3000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
   ```

4. Enable the configuration:  

   ```sh
   sudo ln -s /etc/nginx/sites-available/vaultify /etc/nginx/sites-enabled/
   sudo systemctl restart nginx
   ```

🔹 *Your Vaultify instance will now be accessible via `http://your-domain.com`.*  

---

## **8. Deploying Vaultify with Docker (Alternative Method)**  
For easier deployment, Vaultify provides a **Docker setup**.  

### 🔹 **Using Docker Compose**  
1. Navigate to the Vaultify directory:  

   ```sh
   cd Vaultify
   ```

2. Copy and modify the `.env` file as described earlier.  

3. Start the Docker container:  

   ```sh
   docker-compose up -d
   ```

This will start Vaultify along with a **MongoDB container** for storage.  

---

## **9. Securing Your Self-Hosted Instance**  
If you're hosting Vaultify on a public server, follow these best practices:  

✅ **Use HTTPS** – Secure your instance with an SSL certificate (Let’s Encrypt is free).  
✅ **Enable Firewall Rules** – Allow only required ports (e.g., 443 for HTTPS, 22 for SSH).  
✅ **Disable Root Login** – Prevent unauthorized SSH access.  
✅ **Use Strong Encryption Keys** – Never use weak or default encryption keys.  
✅ **Regularly Update Vaultify** – Keep your instance secure with the latest patches.  

---

## **10. Updating a Self-Hosted Instance**  
To update Vaultify, run the following:  

```sh
git pull origin main
npm install
npm restart
```

🔹 *If using Docker, restart the containers after pulling updates.*  

```sh
docker-compose down
docker-compose up -d
```

---

## **Conclusion**  
Self-hosting Vaultify gives you **full control over your password security**, ensuring data remains private and under your management.  

✅ **Flexible Deployment Options** – Run Vaultify **locally** or on a **private server**.  
✅ **Secure Storage** – Keep your credentials encrypted without cloud reliance.  
✅ **Customizable Setup** – Use **Node.js, Docker, or Nginx** for tailored hosting.  

For further details, visit:  
📌 **[Installation Guide](https://github.com/Vault-Tek/Vaultify/wiki/Vaultify-Wiki-%E2%80%90-Installation-Guide)**  
📌 **[Security Best Practices](https://github.com/Vault-Tek/Vaultify/wiki/Vaultify-Wiki-%E2%80%90-Security)**