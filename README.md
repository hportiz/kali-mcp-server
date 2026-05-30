# kali-mcp-server
Custom Kali Linux MCP server deployed in Docker, integrated with Claude for reconnaissance

---

## Motivation

My motivation for this project was exploring the intersection between LLMs, agents, and cybersecurity. From the first time I heard about MCP servers and how agents could utilize tools like nmap, I was fascinated, though I wrongly judged its complexity going in. This was also a good opportunity to test Claude firsthand and gain real exposure to Docker.

My goal was simple: prompt Claude in plain English, have it scan my local Metasploitable2 VM, and report its findings back to me. It seemed straightforward, but I was excited to learn how AI agents interface with real security tooling. To me this feels like getting a glimpse into where the future of security is headed.

---

## Environment

**Target Machine**
- VM: Metasploitable2 (Linux)
- Hypervisor: VMware Workstation Pro

**Attacker / AI Stack**
- AI: Claude via Claude Desktop
- MCP Server: Custom Kali Linux MCP Server (Docker container)
- Tools available via MCP: nmap, nikto, sqlmap, searchsploit, netcat, curl

---

## Setup

Similar to my other projects, my first step was research, understanding the scope and setting up the environment. I found some helpful resources to kickstart the project, downloaded Claude Desktop, set up Docker Desktop (which included configuring WSL2 on my Windows machine), and downloaded the Metasploitable2 VM I would be targeting.

I also spent time understanding what MCP actually is. MCP (Model Context Protocol) is a protocol developed by Anthropic that allows Claude to connect to external tools and data sources. A good analogy is how GUIs abstract functions into buttons that perform a task. MCP works similarly, acting as a plugin system for AI. With MCP, Claude goes beyond being a language model and can actually execute tasks. When Claude connects to an MCP server it gets handed a set of tools, abstracted functions it can call to do things like run a network scan with nmap.

Once everything was set up, I prompted Claude to generate the files I needed to build the server. The files it gave me were:

- `Dockerfile`: Kali Linux base image + security tools
- `kali_server.py`: MCP server that exposes tools to Claude
- `custom.yaml`: MCP registry config
- `requirements.txt`: Python dependencies
- `CLAUDE.md`: Claude context file

With these files I successfully built the MCP server and was ready to test, though there were some challenges to iron out first.

---

## Challenges

**1. Raw Socket Permission Error**

When I first prompted a scan on my VM, I got back:
```
Couldn't open a raw socket. Error: Operation not permitted
```

The cause was that Docker containers on WSL2 don't have raw network access by default. I had to edit the configuration and add the `--privileged` flag to the Docker run args, then rebuild the image.

**2. nmap Scans Timing Out**

After fixing the first error, a new issue came up where nmap scans were timing out. This took the most time to troubleshoot because I had no idea what was causing it. After manual testing with my own Kali VM and trying different solutions, what ended up working was changing the nmap flags. Instead of `-sV`, I switched to `-sT` (TCP connect scan) and added `-Pn` to skip host discovery.

The reason this worked ties back to the same root issue. WSL2 didn't have access to raw network sockets, so `-sV` wasn't going to work even with `--privileged` granted. A TCP connect scan uses the OS's normal socket API instead, bypassing the limitation entirely. After updating the configuration file and one final rebuild, it was working.

---

## Testing & Results

With everything running, I prompted Claude to run an nmap scan on my target VM and report back what it found. The scan returned 17 open ports including FTP, SSH, Telnet, HTTP, rlogin, Samba, MySQL, VNC, and others, expected from Metasploitable2.

I also went a step further and asked Claude to use `searchsploit` to query the offline Exploit-DB database for known exploits against the discovered services. It found:

- **vsftpd 2.3.4**: Backdoor Command Execution (CVE with a ready-made Metasploit module)
- **Samba 3.x**: Remote Heap Overflow
- **UnrealIRCd 3.2.8.1**: Backdoor Command Execution

---

## How It Works: From Prompt to Result

After completing the lab I wanted to understand exactly what was happening behind the scenes. Based on my research and hands-on experience, here is the full chain when I prompt Claude to scan a machine:

1. Claude understands the request and selects the appropriate tool (e.g. nmap)
2. MCP protocol runs
3. Claude reads the config file for instructions on launching the server
4. Docker spins up the `kali-mcp-server` container
5. `kali_server.py` receives the tool call and runs the correct subprocess based on its function definitions
6. nmap executes inside the Kali container
7. nmap packets (TCP connect scan) are sent to the target
8. The container is destroyed after execution
9. Results travel back up the chain to Claude
10. Claude interprets the output and reports findings back to me

A good way to think about it: Claude is the brain, the MCP server is the hands, and Docker is the environment they both operate in.

---

## What I Learned

I can't really put into words how cool this lab was, especially seeing Claude operate as a pentester. Some takeaways:

**On MCP:** MCP allows AI agents to utilize real tools to perform real tasks. Claude handles the reasoning and intent, the MCP server handles execution, and Docker keeps everything isolated and reproducible.

**On Docker in security contexts:** Running security tools in Docker containers is a really clean approach. You get a fresh Kali environment every single time without maintaining a full VM just for tooling.

**On troubleshooting:** Both issues I ran into came down to the same root cause, WSL2 raw socket limitations. Understanding why the fix worked and not just that it worked was annoying, fun and valuable.

---

## Looking Forward

This lab changed how I think about AI in security workflows. In its current state, Claude isn't replacing a pentester but it can act as a second pair of hands, eyes, or even a second brain. The ability to take a plain English command like "scan this machine," pick the right tool, execute it, and interpret the results is both fascinating and a little terrifying.

This lab opened my mind to the future of AI in cybersecurity. When I think about where this is heading, whether that's AI-assisted pentesters, intelligent security consultants, or even autonomous threat actors, it makes me reflect on how close or far we really are from that being a reality.
