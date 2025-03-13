## **Overview**  
If you encounter issues while using Vaultify, this guide provides solutions to common problems related to **installation, self-hosting, encryption, and general usage**. If your issue is not listed here, consider checking the **GitHub Issues page** or the Vaultify community forums for further assistance.  

---

## **1. Installation Issues**  

### 🔹 **"Command not found" when running `npm install`**  
**Possible Cause:**  
- Node.js and npm are not installed or not added to the system path.  

**Solution:**  
- Verify Node.js installation:  
  ```sh
  node -v
  npm -v
  ```
- If not installed, download and install Node.js from [[nodejs.org](https://nodejs.org/)](https://nodejs.org/).  

### 🔹 **"Permission denied" when installing dependencies**  
**Possible Cause:**  
- Insufficient permissions to install dependencies globally or within the Vaultify directory.  

**Solution:**  
- Run the command with `sudo`:  
  ```sh
  sudo npm install
  ```
- If using Windows, try running PowerShell or Command Prompt as an **Administrator**.  

---

## **2. Server Startup Issues**  

### 🔹 **"Error: Address already in use" when running Vaultify**  
**Possible Cause:**  
- Another process is already using the configured port.  

**Solution:**  
- Identify and kill the process using the port:  
  ```sh
  sudo lsof -i :3000
  sudo kill -9 <PID>
  ```
- Change the port in `.env`:  
  ```env
  PORT=4000
  ```

### 🔹 **"Database connection failed" error**  
**Possible Cause:**  
- MongoDB or SQLite is not running.  

**Solution:**  
- Start MongoDB manually:  
  ```sh
  sudo systemctl start mongod
  ```
- If using SQLite, ensure the database file exists in the correct location.  

---

## **3. Encryption & Login Issues**  

### 🔹 **"Incorrect password" error despite using the right credentials**  
**Possible Cause:**  
- Corrupted encryption keys or incorrect `.env` settings.  

**Solution:**  
- Verify that your `ENCRYPTION_KEY` in the `.env` file matches the one used when the account was created.  
- If the key has changed, you **will not** be able to decrypt previously stored passwords.  

### 🔹 **"Session expired" error immediately after logging in**  
**Possible Cause:**  
- Invalid or missing `SESSION_SECRET`.  

**Solution:**  
- Regenerate a secure session key in `.env`:  
  ```sh
  SESSION_SECRET=$(openssl rand -hex 32)
  ```
- Restart Vaultify:  
  ```sh
  npm restart
  ```

---

## **4. Self-Hosting Issues**  

### 🔹 **"Vaultify is running but I can't access it via my domain"**  
**Possible Cause:**  
- Nginx or firewall is blocking access.  

**Solution:**  
- Check if Vaultify is running:  
  ```sh
  systemctl status vaultify
  ```
- Verify Nginx configuration:  
  ```sh
  sudo nginx -t
  sudo systemctl restart nginx
  ```
- Ensure firewall allows traffic:  
  ```sh
  sudo ufw allow 80
  sudo ufw allow 443
  ```

### 🔹 **Docker container won't start**  
**Possible Cause:**  
- Issues with volume bindings or environment variables.  

**Solution:**  
- Restart Docker and check logs:  
  ```sh
  docker-compose down
  docker-compose up -d
  docker logs vaultify
  ```

---

## **5. UI & Customization Issues**  

### 🔹 **"Themes or customizations are not applying"**  
**Possible Cause:**  
- Caching issues or incorrect configuration files.  

**Solution:**  
- Clear the browser cache and reload.  
- Restart the Vaultify server:  
  ```sh
  npm restart
  ```

---

## **6. Updating Issues**  

### 🔹 **"Vaultify is not working after pulling the latest update"**  
**Possible Cause:**  
- Missing dependency updates.  

**Solution:**  
- Run:  
  ```sh
  git pull
  npm install
  npm restart
  ```

---

## **7. General Debugging Tips**  
✅ Run Vaultify in **verbose mode** for detailed logs:  
```sh
DEBUG=Vaultify:* npm start
```  
✅ Check the **server logs**:  
```sh
tail -f logs/error.log
```  
✅ If all else fails, **create a GitHub issue** with error logs attached.