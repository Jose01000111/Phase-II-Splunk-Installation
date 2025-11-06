# 🚀 Phase II — Splunk Installation 🧩

## 🎯 Goals — Phase II 🧩
- 🖥️ I installed Splunk Enterprise on my server VM  
- 🔒 I set up admin credentials and accessed the web interface  
- 🛡️ I enabled the firewall and opened required ports  
- ✅ I verified that the Splunk service is running and indexes are visible  

---

### ⏩ Download Splunk Enterprise
📝 I downloaded the `.deb` package for Ubuntu on my server VM  

<img width="948" height="356" alt="VMt3aed" src="https://github.com/user-attachments/assets/8aff34a7-2603-47a6-ad59-43493c587ee1" />

---

### ⏩ Install Splunk
📝 I installed Splunk using dpkg and fixed dependencies when needed  

<img width="944" height="248" alt="3Ps8GaI" src="https://github.com/user-attachments/assets/6b569ac9-009c-4e84-a388-4a5b55a1cdce" />

---

### ⏩ Start Splunk
📝 I started Splunk, accepted the license, and enabled it to start on boot  

<img width="946" height="351" alt="LGiQ7R5" src="https://github.com/user-attachments/assets/64acfddc-03ad-42d7-82c5-4e5c41076763" />

---

### ⏩ Enable Firewall

<img width="635" height="477" alt="y2tq4y4" src="https://github.com/user-attachments/assets/2f7ffb9c-2186-4373-8012-38d13865c6d7" />

---

### ⏩ Troubleshooting — Reset/Create Admin User
📝 Since I didn’t have a password or saw “no users exist,” I stopped Splunk, backed up the old password file, created a new admin user, and started Splunk again  

<img width="866" height="261" alt="Rg5Pq9B" src="https://github.com/user-attachments/assets/56dcfe21-490e-4bfa-933b-37e06d5669aa" />

<img width="888" height="27" alt="OfSq2CT" src="https://github.com/user-attachments/assets/2b00ae38-aba8-43d7-b5c0-5b81b224a49a" />

---

### ⏩ Access Web Interface
📝 I opened the browser from my host PC and logged in with my admin credentials  

<img width="772" height="222" alt="EfwiXDc" src="https://github.com/user-attachments/assets/f0bd1b2d-690a-46d0-9839-0ce07094b595" />

---

### ⏩ Basic Post-Install Verification
📝 I verified the Splunk version and checked that indexes are present  

<img width="1266" height="489" alt="OcAxQuR" src="https://github.com/user-attachments/assets/04563c5b-4f29-4abc-82cc-90d93a384e33" />

---

### ✅ Notes
- 📝 Data path: `/opt/splunk/var/lib/splunk/`  
- 📝 Service commands: `/opt/splunk/bin/splunk [start|stop|restart|status]`  
- 📝 Firewall ports must be open: 8000 (web), 8089 (management)  
- 📝 If I forget my password or no users exist, I can reset or recreate the admin user  

---

### 📌 Summary
- 📝 I installed Splunk Enterprise on my server VM  
- 📝 I created admin credentials and accessed the web interface  
- 📝 I configured the firewall for the required ports  
- 📝 I verified that the Splunk service is running and indexes are visible
