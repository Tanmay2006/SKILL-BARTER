# 🚀 SkillBarter Deployment Guide

## Multi-Device Demo Setup

This guide will help you deploy SkillBarter so it works on multiple devices with real-time updates.

---

## 📋 Prerequisites

1. **Java 21+** installed on all devices
2. **Maven** installed on the server
3. **Network access** between devices (same WiFi/LAN or public IP)

---

## 🌐 Step 1: Configure Backend for Network Access

### 1.1 Update Backend Configuration

The backend is already configured to listen on `0.0.0.0` (all network interfaces) in `application.properties`:

```properties
server.address=0.0.0.0  # Listen on all network interfaces
server.port=8081
```

### 1.2 Find Your Server IP Address

**Windows:**
```bash
ipconfig
```
Look for "IPv4 Address" under your network adapter (usually `192.168.x.x` or `10.x.x.x`)

**Mac/Linux:**
```bash
ifconfig
# or
ip addr show
```

### 1.3 Start Backend Server

```bash
cd backend
mvnw.cmd spring-boot:run  # Windows
# or
./mvnw spring-boot:run    # Mac/Linux
```

The server will start on port 8081 and be accessible from other devices on the same network.

---

## 💻 Step 2: Configure Frontend for Multi-Device Access

### 2.1 Update Server URL

Edit `SkillBarter/src/config.properties`:

```properties
# Replace with your server's IP address
server.url=http://YOUR_SERVER_IP:8081/api

# Examples:
# Local network: http://192.168.1.100:8081/api
# Same device: http://localhost:8081/api
# Public server: http://your-server.com:8081/api
```

### 2.2 Copy config.properties to Build Directory

When packaging the app, make sure `config.properties` is included in the JAR or placed in the same directory as the executable.

---

## 📦 Step 3: Package Frontend as JAR

### 3.1 Create Build Script

**Windows (`build.bat`):**
```batch
@echo off
cd SkillBarter\src
javac -d ..\out\production\SkillBarter -sourcepath . Main.java ui\**\*.java ui\components\*.java ui\core\*.java ui\models\*.java ui\panels\*.java
cd ..\out\production\SkillBarter
jar cvfe SkillBarter.jar Main *.*
copy SkillBarter.jar ..\..\..\SkillBarter.jar
echo Build complete! Run with: java -jar SkillBarter.jar
```

**Mac/Linux (`build.sh`):**
```bash
#!/bin/bash
cd SkillBarter/src
javac -d ../out/production/SkillBarter -sourcepath . Main.java ui/**/*.java ui/components/*.java ui/core/*.java ui/models/*.java ui/panels/*.java
cd ../out/production/SkillBarter
jar cvfe SkillBarter.jar Main *.*
cp SkillBarter.jar ../../SkillBarter.jar
echo "Build complete! Run with: java -jar SkillBarter.jar"
chmod +x ../../SkillBarter.jar
```

### 3.2 Create Startup Script

**Windows (`start-backend.bat`):**
```batch
@echo off
cd backend
echo Starting SkillBarter Backend Server...
echo Server will be accessible at: http://%COMPUTERNAME%:8081
echo Or use your IP address from ipconfig
mvnw.cmd spring-boot:run
```

**Windows (`start-frontend.bat`):**
```batch
@echo off
echo Starting SkillBarter Frontend...
echo Make sure config.properties has the correct server URL!
java -jar SkillBarter.jar
pause
```

**Mac/Linux (`start-backend.sh`):**
```bash
#!/bin/bash
cd backend
echo "Starting SkillBarter Backend Server..."
echo "Server will be accessible on port 8081"
./mvnw spring-boot:run
```

**Mac/Linux (`start-frontend.sh`):**
```bash
#!/bin/bash
echo "Starting SkillBarter Frontend..."
echo "Make sure config.properties has the correct server URL!"
java -jar SkillBarter.jar
```

---

## 📱 Step 4: Deploy to Multiple Devices

### 4.1 On the Server Device

1. **Start the backend:**
   ```bash
   ./start-backend.bat  # Windows
   # or
   ./start-backend.sh   # Mac/Linux
   ```

2. **Note the IP address** displayed or find it with `ipconfig`/`ifconfig`

3. **Share the IP address** with other devices

### 4.2 On Each Client Device

1. **Copy the frontend JAR** (`SkillBarter.jar`) to the device

2. **Create/Edit `config.properties`** in the same directory as the JAR:
   ```properties
   server.url=http://SERVER_IP:8081/api
   ```
   Replace `SERVER_IP` with the server's IP address

3. **Run the frontend:**
   ```bash
   java -jar SkillBarter.jar
   ```

---

## ✅ Step 5: Test Multi-Device Access

### 5.1 Test Checklist

- [ ] Backend starts successfully on server
- [ ] Backend accessible from server device at `http://localhost:8081/api/users`
- [ ] Backend accessible from client device at `http://SERVER_IP:8081/api/users`
- [ ] Frontend connects to backend on server device
- [ ] Frontend connects to backend on client devices
- [ ] Users can login from different devices
- [ ] Users can post courses from any device
- [ ] Courses appear in real-time on all devices (updates every 5 seconds)
- [ ] All interactions work across devices

### 5.2 Troubleshooting

**Backend not accessible from other devices:**
- Check firewall settings (allow port 8081)
- Verify server is on same network
- Check `server.address=0.0.0.0` in `application.properties`
- Try accessing `http://SERVER_IP:8081/api/users` from browser

**Frontend can't connect:**
- Verify `config.properties` has correct server URL
- Check server IP address hasn't changed
- Ensure backend is running
- Check network connectivity

**Real-time updates not working:**
- Verify courses are being posted successfully
- Check network latency (updates every 5 seconds)
- Look for errors in console

---

## 🔥 Features Enabled

✅ **Multi-Device Login** - Users can login from any device  
✅ **Real-Time Course Updates** - Courses appear automatically (5-second polling)  
✅ **Course Posting** - Users can post courses from any device  
✅ **Network Configuration** - Easy server URL configuration via `config.properties`  
✅ **Cross-Platform** - Works on Windows, Mac, and Linux  

---

## 📝 Quick Start Commands

### Server Device:
```bash
# Start backend
cd backend
mvnw spring-boot:run

# Note the IP address (e.g., 192.168.1.100)
```

### Client Devices:
```bash
# Edit config.properties
server.url=http://192.168.1.100:8081/api

# Run frontend
java -jar SkillBarter.jar
```

---

## 🎯 Demo Flow

1. **Start backend on server** (laptop/desktop)
2. **Note the server IP address**
3. **Configure and run frontend on server device**
4. **Configure and run frontend on other devices** (phones, tablets, other laptops)
5. **Register users from different devices**
6. **Post courses from different devices**
7. **Watch courses appear in real-time on all devices**

---

## 🔒 Security Notes

⚠️ **For Demo Only**: This configuration allows access from any device on the network. For production:
- Add authentication/authorization
- Use HTTPS
- Implement proper CORS policies
- Add rate limiting
- Use a production database (not H2 in-memory)

---

## 📞 Support

If you encounter issues:
1. Check backend logs for errors
2. Check frontend console for connection errors
3. Verify network connectivity
4. Ensure firewall allows port 8081
5. Verify `config.properties` has correct server URL

---

**Happy Deploying! 🚀**

