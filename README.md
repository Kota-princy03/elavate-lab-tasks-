# elavate-lab-tasks-
# Task 1: Scan Your Local Network for Open Ports

# Objective
To Learn to discover open ports on devices in your local network to understand 
network exposure. 
Tools:  Nmap (free), Wireshark (optional).

 Hints/Mini Guide:
 1.Insta l Nmap from official website.
 2.Find your local IP range (e.g., 192.168.1.0/24).
 3.Run: nmap -sS 192.168.1.0/24 to perform TCP SYN scan.
 4.Note down IP addresses and open ports found.
 5.Optiona ly analyze packet capture with Wireshark.
 6.Research common services running on those ports.
 7.Identify potential security risks from open ports.
 8.Save scan results as a text or HTML file.

# Step-1
## Download Nmap installer
Go to the official [Nmap download page] and choose the Windows installer (e.g. nmap‑setup.exe) under the “Microsoft Windows binaries” section 

Run the installer as Administrator
Locate the downloaded EXE, right‑click → Run as administrator. Accept prompts for User Account Control and license terms 

Select components
Keep defaults—install Nmap, optional Zenmap GUI, and Npcap/WinPcap for packet capture capability 

Optional: Add to PATH
The installer usually adds Nmap to your system PATH. If not, manually add C:\Program Files (x86)\Nmap via System Properties > Environment Variables 

Verify installation
Open Command Prompt (ensure Administrator mode), run

# Step-2
## Find your local IP range

--> Open Command Prompt and run: ipconfig
Scan the Network
All scans should run in an elevated Command Prompt (right‑click → Run as administrator).
1--Ping scan (host discovery)
    nmap -sn 192.168.43.0/24


<img width="931" height="744" alt="Screenshot 2025-08-06 150045" src="https://github.com/user-attachments/assets/325194cb-1a8f-4e5b-bd5c-75536fdf12aa" />


2--SYN stealth scan (default ~1000 ports)
    nmap -sS 192.168.43.0/24
    

<img width="946" height="756" alt="Screenshot 2025-08-06 150113" src="https://github.com/user-attachments/assets/2af7ac9d-6c0b-44f7-a2a5-a58c8cd5ddda" />

# step--3
## 3.Run: nmap -sS 192.168.1.0/24 to perform TCP SYN scan.
### 4.Note down IP addresses and open ports found.

3--Full TCP port scan on each live host
  nmap -sS -p- -T4 192.168.1.0/24
–-> -p- scans all 65,535 TCP ports, -T4 speeds up timing

<img width="946" height="756" alt="Screenshot 2025-08-06 150113" src="https://github.com/user-attachments/assets/429c3c7b-f251-49da-9698-03e9f069dfe8" />

<img width="900" height="743" alt="Screenshot 2025-08-06 150128" src="https://github.com/user-attachments/assets/197f5432-f6af-4a51-9afb-545e2b9914bd" />

<img width="1277" height="753" alt="Screenshot 2025-08-06 153021" src="https://github.com/user-attachments/assets/2e67e0be-fbf2-4170-9163-7474e5110129" />

4-- Detailed scan with service, version, and OS detection
nmap -sS -p- -sV -O -A 192.168.1.0/24
–-> -sV detects service versions, -O tries OS fingerprinting, -A bundles multiple advanced options


<img width="1105" height="736" alt="Screenshot 2025-08-06 153042" src="https://github.com/user-attachments/assets/7e5e9758-29eb-431e-82ed-f7772d913aa5" />

<img width="1357" height="738" alt="Screenshot 2025-08-06 153109" src="https://github.com/user-attachments/assets/9c48cd1f-7684-4823-ad89-83f240a29d09" />

# step--4
## 4.Note down IP addresses and open ports found.

### Save & Export Results
### -->Plain text:
  ## nmap -oN results.txt ...

  <img width="863" height="321" alt="Screenshot 2025-08-06 153708" src="https://github.com/user-attachments/assets/a0c86c20-7d78-4d51-920a-500786bcc950" />

##  "C:\Users\PRINCY\results.txt" saved here.

# Skills Learned

- Enhanced knowledge of network protocols and security vulnerabilities.
- Port scanning
- TCP SYN scan
- IP ranges
- network reconnaissance
- open ports
- network security basic
- Development of critical thinking and problem-solving skills in cybersecurity.
