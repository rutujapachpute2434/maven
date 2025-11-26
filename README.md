## **Steps you followed after creating the script**

1. Opened the terminal and created `maven_setup.sh`:

```bash
vim maven_setup.sh
```

2. **Copied the script content** into the file.
```bash
#!/bin/bash

# Exit immediately on error
set -e

echo "🚀 Updating system..."
sudo apt update -y

echo "☕ Installing Java (OpenJDK 17)..."
sudo apt install -y openjdk-17-jdk

echo "📦 Installing Maven..."
sudo apt install -y maven

echo "✅ Java & Maven Installed:"
java -version
mvn -version

# Variables
APP_NAME="my-webapp"
GROUP_ID="com.example"
APP_DIR="/home/ubuntu/$APP_NAME"

echo "📂 Creating Maven Web Project..."
mvn archetype:generate \
    -DgroupId=$GROUP_ID \
    -DartifactId=$APP_NAME \
    -DarchetypeArtifactId=maven-archetype-webapp \
    -DinteractiveMode=false

cd $APP_DIR

echo "📝 Creating a correct pom.xml..."
cat > pom.xml <<EOL
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>$GROUP_ID</groupId>
  <artifactId>$APP_NAME</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>war</packaging>

  <build>
    <plugins>
      <plugin>
        <groupId>org.eclipse.jetty</groupId>
        <artifactId>jetty-maven-plugin</artifactId>
        <version>9.4.54.v20240208</version>
        <configuration>
          <httpConnector>
            <port>8080</port>
          </httpConnector>
        </configuration>
      </plugin>
    </plugins>
  </build>

</project>
EOL

echo "💻 Creating index.jsp..."
mkdir -p src/main/webapp
cat > src/main/webapp/index.jsp << 'EOF'
<html>
  <body>
    <h1 style="color:red; text-align:center;">
      Hello Maven Web App on AWS EC2 (Port 8080)
      Its all automatic BROOOO!!!!!!!!!!!!
    </h1>
  </body>
</html>
EOF

echo "🛡️ Configuring firewall for port 8080..."
sudo ufw allow 8080/tcp
sudo ufw --force enable

echo "🛠️ Creating systemd service for auto-start..."
sudo bash -c "cat > /etc/systemd/system/maven-webapp.service <<EOL
[Unit]
Description=Maven Jetty Web Application
After=network.target

[Service]
Type=simple
WorkingDirectory=$APP_DIR
ExecStart=/usr/bin/mvn jetty:run
Restart=always
User=ubuntu

[Install]
WantedBy=multi-user.target
EOL"

echo "🔄 Reloading systemd and enabling service..."
sudo systemctl daemon-reload
sudo systemctl enable maven-webapp.service
sudo systemctl start maven-webapp.service

# Detect EC2 public IP
EC2_PUBLIC_IP=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)

echo "✅ Setup complete!"
echo "👉 Open in browser: http://$EC2_PUBLIC_IP:8080/"

```

4. **Saved the file** using:

```
:wq!
```

4. **Made the script executable**:

```bash
 chmod +x maven_setup.sh
```

5. **Ran the script**:

```bash
 ./maven_setup.sh
```

6. **Added ports 22, 80, 8080 to Security Group** while creating EC2 instance:

* 22 → SSH access
* 80 → Optional web access (common HTTP port)
* 8080 → Jetty web app port

7. **Accessed your app** via browser:

```
 http://<EC2_PUBLIC_IP>:8080/
```

---

Sure! Here’s a **normal, simple summary** of what your `maven_setup.sh` script does and the steps you followed:

---
