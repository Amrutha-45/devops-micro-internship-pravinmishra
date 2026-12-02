# Assignment 3 — Production Maintenance Drill (OPS Checklist)

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will treat your already deployed React application (on Ubuntu VM with Nginx) as a live production system. You will perform structured operational checks covering network validation, service health, log analysis, resource monitoring, configuration verification, and incident simulation with recovery — mirroring real on-call DevOps responsibilities.

---

# Task 1 — Server Access & Networking Validation

## Goal

Verify that the deployed React application is reachable from the browser and confirm basic network connectivity of the Ubuntu VM.

### Evidence

#### Screenshot 1 — Browser showing the React app with your Full Name visible on the UI

<img width="933" height="927" alt="Screenshot 2026-10-14 195340" src="https://github.com/user-attachments/assets/816c6b77-d49c-48ed-af57-7db75918164e" />


#### Screenshot 2 — Output of `ip a`

<img width="926" height="482" alt="image" src="https://github.com/user-attachments/assets/bc7e1da0-7299-4c89-9b71-919958fd5e08" />


#### Screenshot 3 — Output of `sudo ss -tulpen`

<img width="950" height="867" alt="image" src="https://github.com/user-attachments/assets/f3abd280-32a6-4fce-bd5a-9408c9cf86ec" />


#### Screenshot 4 — Output of `sudo ufw status`

<img width="620" height="50" alt="image" src="https://github.com/user-attachments/assets/2cb6b9c9-6796-4783-a855-dc59c0f39558" />


### Notes

Answer the following in your own words:

**1. What proves Nginx is listening on 0.0.0.0:80?**

The sudo ss -tulpen command shows TCP LISTEN on 0.0.0.0:80, with Nginx listed as the process. This confirms that Nginx is listening on port 80 on all IPv4 interfaces

**2. What proves SSH is active on port 22?**

Port 22 is not shown in my current output. Therefore, I cannot confirm that SSH is listening on port 22 from this check.

**3. Did you find any unexpected open ports? Explain briefly.**

I found ports 53 and 323 in addition to port 80. Port 53 is used for DNS resolution, and port 323 is associated with time synchronization. These appear to be system services, but their necessity should be verified.

# Task 2 — Service Health & Systemd Validation (Nginx)

## Goal

Verify that Nginx is properly installed, running, enabled at boot, and safely configured.

### Evidence

#### Screenshot 1 — Output of `systemctl status nginx --no-pager`

<img width="912" height="745" alt="image" src="https://github.com/user-attachments/assets/8a4089bd-5f81-4afe-8bc1-7a95a4021e47" />


#### Screenshot 2 — Output of `sudo nginx -t`

<img width="851" height="125" alt="image" src="https://github.com/user-attachments/assets/455b41e6-6d47-4229-9d2e-6fef9abeebdc" />


#### Screenshot 3 — Output of `sudo ss -lptn '( sport = :80 )'`

<img width="950" height="375" alt="image" src="https://github.com/user-attachments/assets/645b6b52-e3c1-4994-a7a7-8adecd6ddaa3" />


### Notes

Answer the following in your own words:

**1. What happens if Nginx fails to restart in production?**

If Nginx fails to restart, the website may become unavailable to users, causing service downtime. I would check the error logs, identify the problem, fix the configuration, and restart the service safely.

**2. What's your basic rollback plan?**

I would keep a backup of the previous working configuration and application build. If a new deployment fails, I would restore the backup, test the configuration using sudo nginx -t, and restart Nginx to restore the service.

# Task 3 — Logs & Request Trace

## Goal

Verify real traffic flow and analyze logs to understand system behavior and errors.

### Evidence

#### Screenshot 1 — Output of `sudo tail -n 30 /var/log/nginx/access.log`

<img width="920" height="120" alt="image" src="https://github.com/user-attachments/assets/1ae80c73-17a0-49a5-b5df-4187db71ffa8" />


#### Screenshot 2 — Output of `sudo tail -n 30 /var/log/nginx/error.log`

<img width="908" height="65" alt="image" src="https://github.com/user-attachments/assets/2b10f7a3-2b6a-4f42-95ec-5f0ac96dcf60" />


#### Screenshot 3 — Output of `sudo journalctl -u nginx --no-pager -n 50`

<img width="917" height="1010" alt="image" src="https://github.com/user-attachments/assets/3316d55f-1a9f-42f9-8eec-ae9c0f372ee3" />


### Notes

Answer the following in your own words:

**1. Were there any errors in the logs?**

- If yes, mention 1–2 example error lines from the logs and explain what each one means in simple terms.
- If no, explain what it means if the error log is empty or shows no recent errors during your check.

No, I did not find any recent errors in the Nginx error log during my check. The empty output indicates that no error messages were recorded in the checked log entries.

**2. If there were no errors, what does that indicate about the system?**

It indicates that Nginx is functioning normally during the checked period, with no recorded configuration or request-processing errors.

**3. Based on the access logs, were your curl requests visible in the log entries? What does that prove about traffic flow?**

Yes, my curl request was visible in the Nginx access log with HTTP status code 200. This proves that the request successfully reached the Nginx server, was processed, and was recorded in the access log.

# Task 4 — System Resource Health Check (Capacity Red Flags)

## Goal

Assess server capacity and detect potential performance or failure risks.

### Evidence

#### Screenshot 1 — Output of `uptime`

<img width="850" height="86" alt="image" src="https://github.com/user-attachments/assets/459aabef-be0b-495b-ae02-a52662f6e5b9" />


#### Screenshot 2 — Output of `free -h`

<img width="942" height="175" alt="image" src="https://github.com/user-attachments/assets/7d523aaa-c2d3-4b09-8873-c991c27694ff" />


#### Screenshot 3 — Output of `df -h`

<img width="916" height="468" alt="image" src="https://github.com/user-attachments/assets/2e3692f2-dc34-4a3b-aa88-dd9c286cf896" />


#### Screenshot 4 — Output of `sudo du -sh /var/* | sort -h`

<img width="783" height="380" alt="image" src="https://github.com/user-attachments/assets/ad2f9e2c-3039-4622-a480-aec152e1210b" />


### Notes

Answer the following in your own words:

**1. Which resource looks most critical right now? (CPU/load, memory, or disk) Explain why.**

The most critical resource is the one showing the highest utilization compared with its available capacity. I checked CPU load, memory usage, and disk usage to identify potential resource bottlenecks.

**2. What happens if disk becomes 100% full in a production server?**

If the disk becomes 100% full, the server may fail to store new files, logs, and application data. Applications may stop working correctly, deployments may fail, and services such as Nginx may experience errors. Regular disk monitoring and log cleanup help prevent this issue

# Task 5 — Configuration & Deployment Verification

## Goal

Ensure the correct React build is deployed and Nginx is serving it properly.

### Evidence

#### Screenshot 1 — Output of `ls -lah /var/www/html | head -n 20`

<img width="787" height="258" alt="image" src="https://github.com/user-attachments/assets/daa990ee-41fe-445d-9135-703b95d719f6" />


#### Screenshot 2 — Output of `grep -R "Deployed by" -n /var/www/html 2>/dev/null | head`

<img width="931" height="125" alt="image" src="https://github.com/user-attachments/assets/ed9a8ebd-ea82-46b3-958a-4e920c7f624d" />


#### Screenshot 3 — Output of `grep -n "try_files" /etc/nginx/sites-available/default`

<img width="938" height="123" alt="image" src="https://github.com/user-attachments/assets/a02e4fc0-d35c-44dd-9401-0da7c2ebb9de" />


### Notes

Answer the following in your own words:

**1. How do you confirm that the correct version of the application is deployed?**

"I verify the deployed application by checking the files inside /var/www/html, confirming the deployment information, and reviewing the Nginx configuration. I also open the application in a browser and check whether the latest changes are visible. This confirms that the correct build is deployed and served by Nginx."

# Task 6 — Nginx Configuration Failure Simulation

## Goal

Simulate a real-world Nginx misconfiguration and recover the service safely.

### Evidence

#### Screenshot 1 — Output of `sudo nginx -t` showing the syntax error (broken config)

<img width="803" height="85" alt="image" src="https://github.com/user-attachments/assets/e8651c90-dcb3-4c6d-9143-84fad001ffb1" />


#### Screenshot 2 — Output of `sudo nginx -t` showing syntax ok (fixed config)

<img width="803" height="85" alt="image" src="https://github.com/user-attachments/assets/81306c5a-a2e8-4903-bf38-4b64e786516b" />


#### Screenshot 3 — Output of `curl -I http://<public-ip>` confirming recovery (200 OK)

<img width="680" height="278" alt="image" src="https://github.com/user-attachments/assets/e8a232e7-5e19-4360-ac69-10afa4675899" />


### Notes

Answer the following in your own words:

**1. What caused the configuration failure?**

The configuration failure was caused by adding an invalid directive (invalid_directive;) inside the Nginx server block. Nginx did not recognize this directive, resulting in a syntax error.

**2. How did you fix the issue?**

I restored the original Nginx configuration from the backup file and ran sudo nginx -t again. The configuration test passed successfully, confirming that the syntax was correct.

**3. How can you avoid this kind of issue in real production systems?**

To avoid this issue, always take a backup of the existing Nginx configuration before making changes. Test the configuration using sudo nginx -t before applying it. Use proper staging environments, review configuration changes, and maintain a rollback plan to restore the previous working configuration if something goes wrong.

# Task 7 — Web Application Failure Simulation

## Goal

Simulate missing deployment content and recover the application safely.

### Evidence

#### Screenshot 1 — Output of `curl -I http://<public-ip>` showing failure (non-200 response)

<img width="725" height="217" alt="image" src="https://github.com/user-attachments/assets/164c77c6-34f4-4a46-b77e-efe676e8dc41" />


#### Screenshot 2 — Output of `curl -I http://<public-ip>` confirming recovery (200 OK)

<img width="770" height="290" alt="image" src="https://github.com/user-attachments/assets/c8181cc0-9acd-4227-96ca-38ef3f41f334" />


### Notes

Answer the following in your own words:

**1. What caused the application to break in this scenario?**

The application broke because the index.html homepage file was temporarily moved from the Nginx web root directory. As a result, Nginx could not find the homepage to serve.

**2. How did you fix the issue and restore the application?**

I restored the index.html file from its backup to the /var/www/html/ directory. Then I used the curl -I command to verify that the application was working again and returning HTTP 200 OK.

**3. What steps would you take to prevent this kind of issue in real production systems?**

I would maintain regular backups, verify deployment files before releasing updates, use version control, test the application after deployment, and maintain a rollback plan to restore the previous working version if a deployment fails.

# Task 8 — Security & Reliability Review

## Goal

Review and reflect on the security and reliability practices applied during this assignment.

### Security & Reliability Notes

Answer the following in your own words:

**1. Why is SSH key-based authentication more secure than sharing passwords?**

SSH key-based authentication is more secure because it uses a public and private key pair. It reduces the risk of password guessing and unauthorized access. The private key remains with the authorized user.

**2. Why should only required ports be open on a production server?**

Only required ports should be open to reduce the attack surface and prevent unauthorized access. Closing unnecessary ports improves server security.

**3. Why is it important for Nginx to be enabled on boot?**

Enabling Nginx on boot ensures that the web server starts automatically whenever the server restarts. This helps maintain website availability without manual intervention.

**4. What are the risks of sharing secrets, keys, or credentials publicly?**

Sharing secrets, keys, or credentials publicly can allow unauthorized people to access servers, applications, and sensitive data. It may lead to data theft, service disruption, and security breaches.

**5. Why should cloud resources be stopped or terminated when they are no longer needed?**

Unused cloud resources may continue generating charges and can create unnecessary security risks. Stopping or terminating them helps reduce costs and improve security.
# LinkedIn Post (Required)

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/dtvYzCzP

#### Screenshot — Published LinkedIn post

<img width="715" height="947" alt="image" src="https://github.com/user-attachments/assets/b8852c6a-e6eb-4098-9498-9bd0a057cee7" />


# Submission Instructions

- Add all required screenshots in your submission
- Full name must be visible in required screenshots
- Do not expose sensitive information (keys, passwords, account IDs)

---

# Completion Checklist

- [ ] Task 1: Screenshots (browser, ip a, ss -tulpen, ufw status) + Notes answered
- [ ] Task 2: Screenshots (nginx status, nginx -t, ss port 80) + Notes answered
- [ ] Task 3: Screenshots (access log, error log, journalctl) + Notes answered
- [ ] Task 4: Screenshots (uptime, free -h, df -h, du -sh) + Notes answered
- [ ] Task 5: Screenshots (ls html, grep deployed by, grep try_files) + Notes answered
- [ ] Task 6: Screenshots (nginx -t fail, nginx -t pass, curl recovery) + Notes answered
- [ ] Task 7: Screenshots (curl failure, curl recovery) + Notes answered
- [ ] Task 8: Security & Reliability Notes answered
- [ ] LinkedIn post published and URL submitted
- [ ] Full Name visible in all required screenshots
- [ ] No sensitive data exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
