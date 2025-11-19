# 🧩 Prerequisites – Required Tools

Before starting the setup or installation process, make sure the following tools are installed and available on your machine.

---

## ✅ Required Software

### 1. Visual Studio Code (VS Code)
- [ ] **Installed / On Machine**
- **Purpose:** Editing configuration files, scripts, Markdown documentation, and code.
- **Download:** https://code.visualstudio.com/
- **Notes:**  
  - Highly recommended for editing `web.config`, JSON files, and Markdown documentation.  
  - Supports extensions for XML, JSON, Markdown, PowerShell, and Git integration.  
  - Provides excellent search, formatting, and quick-edit tools.  

---

### 2. Lightshot
- [ ] **Installed / On Machine**
- **Purpose:** Quick and easy screenshots for documentation and troubleshooting.
- **Download:** https://app.prntscr.com/
- **Notes:**  
  - Allows instant capture using the **Print Screen** button.  
  - Supports arrows, highlights, blur, text, and annotations — perfect for installation guides.  
  - Easy sharing via link or saving locally.  

---

### 3. draw.io (diagrams.net)
- [ ] **Installed / On Machine**
- **Purpose:** Creating and editing architecture diagrams, flowcharts, and system documentation.
- **Download:** https://www.diagrams.net/
- **Notes:**  
  - Supports structured diagrams for Q-Flow components, DB structure, IIS flows, and networking.  
  - Can export to PNG, SVG, PDF, or embed into Markdown files.  

---

### 4. WinRAR
- [ ] **Installed / On Machine**
- **Purpose:** Extracting ZIP/RAR files, installation packages, and compressed Q-Flow components.
- **Download:** https://www.win-rar.com/
- **Notes:**  
  - Useful for unpacking Q-Flow installation files, Public Connector packages, and archived DLL bundles.  
  - Supports ZIP, RAR, 7z, TAR, and more.  
  - Handles long paths and protected archives more reliably than default Windows tools.  

---

## 🧠 Additional Recommendations
- [ ] Administrator permissions available on the machine.  
- [ ] .NET Framework or .NET Runtime installed (if required).  
- [ ] Network access to all necessary servers verified.  

---

# 🛡️ DB Wizard User Permissions

To run the **Q-Flow DB Wizard** successfully, the SQL user executing the wizard must be a **System Administrator** and must have the following permissions:

- [ ] **sysadmin** server role  
- [ ] Permission to create, modify, and delete databases  
- [ ] Permission to execute all installation and upgrade scripts  

### ⚠️ Important Notes
- The DB Wizard may fail or stop unexpectedly if the user does not have full **sysadmin** privileges.  
- In multi-server environments, verify that the required permissions exist on the **specific SQL instance** used by Q-Flow.  
- After assigning or updating permissions, restart the DB Wizard to ensure changes take effect.


