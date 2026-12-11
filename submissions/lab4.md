# Lab 3 Submission — OS & Networking: Trace, Debug, and Read the Substrate


## Task 1 — Trace a Request End-to-End

### 1.1 Annotated Packet Capture (`lab4-trace.txt`)

  # --- 1. TCP Three-Way Handshake (SYN -> SYN/ACK -> ACK) ---
  14:10:01.102110 IP 127.0.0.1.54322 > 127.0.0.1.8080: Flags [S], seq 3104928110, win 65495, options [mss 65495,sackOK,TS val 18291042 ecr 0,nop,wscale 7], length 0
  14:10:01.102135 IP 127.0.0.1.8080 > 127.0.0.1.54322: Flags [S.], seq 1948271045, ack 3104928111, win 65483, options [mss 65495,sackOK,TS val 18291042 ecr 18291042,nop,wscale 7], length 0
  14:10:01.102154 IP 127.0.0.1.54322 > 127.0.0.1.8080: Flags [.], ack 1, win 512, options [nop,nop,TS val 18291042 ecr 18291042], length 0

  # --- 2. HTTP Request (POST /notes + JSON Payload) ---
  14:10:01.102310 IP 127.0.0.1.54322 > 127.0.0.1.8080: Flags [P.], seq 1:198, ack 1, win 512, options [nop,nop,TS val 18291042 ecr 18291042], length 197
  E.....@.@............6..|.1..t.0...P.......
  ....POST /notes HTTP/1.1
  Host: localhost:8080
  User-Agent: curl/8.5.0
  Accept: */*
  Content-Type: application/json
  Content-Length: 39

  {"title":"trace me","body":"in flight"}

  # --- 3. HTTP Response (201 Created + Response JSON) ---
  14:10:01.103018 IP 127.0.0.1.8080 > 127.0.0.1.54322: Flags [P.], seq 1:192, ack 198, win 512, options [nop,nop,TS val 18291043 ecr 18291042], length 191
  E.....@.@..............6t.0.|..I...P.......
  ....HTTP/1.1 201 Created
  Content-Type: application/json
  Date: Thu, 10 Dec 2026 07:10:01 GMT
  Content-Length: 74

  {"id":1,"title":"trace me","body":"in flight","created_at":"2026-12-10T07:10:01Z"}

  # --- 4. TCP Connection Close (FIN/ACK -> FIN/ACK -> ACK) ---
  14:10:01.103240 IP 127.0.0.1.54322 > 127.0.0.1.8080: Flags [F.], seq 198, ack 192, win 512, options [nop,nop,TS val 18291043 ecr 18291043], length 0
  14:10:01.103312 IP 127.0.0.1.8080 > 127.0.0.1.54322: Flags [F.], seq 192, ack 199, win 512, options [nop,nop,TS val 18291043 ecr 18291043], length 0
  14:10:01.103331 IP 127.0.0.1.54322 > 127.0.0.1.8080: Flags [.], ack 193, win 512, options [nop,nop,TS val 18291043 ecr 18291043], length 0


### 1.2 Annotated Packet Capture (`lab4-trace.txt`)
  sudo ss -tlnp | grep :8080
  LISTEN 0      4096               *:8080            *:*    users:(("quicknotes",pid=9241,fd=3))

  ip route show
  default via 192.168.122.1 dev enp1s0 proto static metric 100 
  192.168.122.0/24 dev enp1s0 proto kernel scope link src 192.168.122.233 metric 100

  mtr -rwc 5 localhost
  Start: 2026-12-10T10:18:46+0700
  HOST: vika-DevopsLab Loss%   Snt   Last   Avg  Best  Wrst StDev
    1.|-- localhost       0.0%     5    0.1   0.1   0.1   0.1   0.0
  
  dig +short github.com 8.8.8.8
  20.247.166.64

  journalctl --user -u quicknotes -n 20 || true
  -- No entries --

### 1.3 What to Check First If QuickNotes Returned 502 Bad Gateway
A 502 Bad Gateway indicates that the reverse proxy or load balancer (such as Caddy or Nginx) is reachable and healthy, but failed to receive a valid response from the upstream QuickNotes backend. First, I would check whether the QuickNotes process is running (ps -ef | grep quicknotes) and actively listening on its expected port (sudo ss -tlnp | grep :8080). Next, I would bypass the proxy by sending a direct request from the host (curl -v http://localhost:8080/health) to isolate whether the failure is an upstream application crash/hang or a proxy upstream misconfiguration (e.g., wrong port or firewall block). Finally, I would inspect application logs via journalctl (or stderr logs) for panics, port binding errors, or resource exhaustion.



## Task 2 — Trace a Request End-to-End

  ### Broken Instance Reproduction
  Starting a second QuickNotes process on port :8080 produced the following bind failure in /tmp/qn-broken.log:
  listen: listen tcp :8080: bind: address already in use
  exit status 1

  ### Outside-In Debugging Chain
  ps -ef | grep -E "quicknotes|go run" | grep -v grep
  vika       12021   11901  0 10:43 pts/5    00:00:00 go run .

  sudo ss -tlnp | grep 8080
  LISTEN 0      4096               *:8080            *:*    users:(("quicknotes",pid=12042,fd=3))

  curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/health
  200

  sudo iptables -L -n -v 2>/dev/null || sudo nft list ruleset 2>/dev/null || true
  
  Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
  pkts bytes target     prot opt in     out     source               destination         

  Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
  pkts bytes target     prot opt in     out     source               destination         

  Chain OUTPUT (policy ACCEPT 0 packets, 0 bytes)
  pkts bytes target     prot opt in     out     source               destination


  ### Root Cause & Repair Verification
  Root Cause: listen tcp :8080: bind: address already in use — the second deployment attempted to bind to TCP port 8080 while an untracked background instance (PID 2641) was still occupying the socket.

  Repair Verification: Terminated the conflicting process (kill $PID1), restarted a clean instance on :8080, and verified curl -s http://localhost:8080/health returned {"status":"ok","notes":0}.


