# Lab 7 Submission — Configuration Management: Deploy QuickNotes via Ansible

## Task 1 — Idempotent Deploy to the Lab 5 VM

### 1.1 Artifacts (`inventory.ini`, `playbook.yaml`, `quicknotes.service.j2`)

---- ansible/inventory.ini ----
[quicknotes_servers]
quicknotes-vm ansible_host=192.168.121.80 ansible_port=22 ansible_user=vagrant ansible_ssh_private_key_file=.vagrant/machines/default/libvirt/private_key ansible_ssh_common_args='-o StrictHostKeyChecking=no'


---- ansible/templates/quicknotes.service.j2 ----
[Unit]
Description=QuickNotes REST API Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User={{ app_user }}
Group={{ app_group }}
WorkingDirectory={{ data_dir }}
Environment="ADDR={{ listen_addr }}"
Environment="DATA_PATH={{ data_path }}"
Environment="SEED_PATH={{ seed_path }}"
ExecStart=/usr/local/bin/quicknotes
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target


---- ansible/playbook.yaml ----
- name: Deploy QuickNotes service idempotently
  hosts: quicknotes_servers
  become: true
  gather_facts: false

  vars:
    app_user: quicknotes
    app_group: quicknotes
    data_dir: /var/lib/quicknotes
    data_path: /var/lib/quicknotes/notes.json
    seed_path: /var/lib/quicknotes/seed.json
    listen_addr: ":8080"

  tasks:
    - name: Create dedicated quicknotes system group
      ansible.builtin.group:
        name: "{{ app_group }}"
        system: true
        state: present

    - name: Create dedicated quicknotes system user (no login shell)
      ansible.builtin.user:
        name: "{{ app_user }}"
        group: "{{ app_group }}"
        system: true
        shell: /usr/sbin/nologin
        create_home: false
        state: present

    - name: Ensure data directory exists with secure permissions
      ansible.builtin.file:
        path: "{{ data_dir }}"
        state: directory
        owner: "{{ app_user }}"
        group: "{{ app_group }}"
        mode: "0750"

    - name: Copy QuickNotes static binary
      ansible.builtin.copy:
        src: files/quicknotes
        dest: /usr/local/bin/quicknotes
        owner: root
        group: root
        mode: "0755"
      notify: Restart quicknotes

    - name: Copy seed.json to data directory
      ansible.builtin.copy:
        src: files/seed.json
        dest: "{{ seed_path }}"
        owner: "{{ app_user }}"
        group: "{{ app_group }}"
        mode: "0640"

    - name: Render QuickNotes systemd service unit
      ansible.builtin.template:
        src: templates/quicknotes.service.j2
        dest: /etc/systemd/system/quicknotes.service
        owner: root
        group: root
        mode: "0644"
      notify: Restart quicknotes

    - name: Enable and start QuickNotes systemd service
      ansible.builtin.systemd:
        name: quicknotes
        enabled: true
        state: started
        daemon_reload: true

  handlers:
    - name: Restart quicknotes
      ansible.builtin.systemd:
        name: quicknotes
        state: restarted
        daemon_reload: true

### 1.2 First Run PLAY RECAP & Endpoint Verification
-->> First Run Output:
ansible-playbook -i ansible/inventory.ini ansible/playbook.yaml

PLAY [Deploy QuickNotes service idempotently] ***********************************************************************************************************************************************************************

TASK [Create dedicated quicknotes system group] *********************************************************************************************************************************************************************
[WARNING]: Platform linux on host quicknotes-vm is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of another Python interpreter could change the meaning of that path. See
https://docs.ansible.com/ansible-core/2.18/reference_appendices/interpreter_discovery.html for more information.
changed: [quicknotes-vm]

TASK [Create dedicated quicknotes system user (no login shell)] *****************************************************************************************************************************************************
changed: [quicknotes-vm]

TASK [Ensure data directory exists with secure permissions] *********************************************************************************************************************************************************
changed: [quicknotes-vm]

TASK [Copy QuickNotes static binary] ********************************************************************************************************************************************************************************
changed: [quicknotes-vm]

TASK [Copy seed.json to data directory] *****************************************************************************************************************************************************************************
changed: [quicknotes-vm]

TASK [Render QuickNotes systemd service unit] ***********************************************************************************************************************************************************************
changed: [quicknotes-vm]

TASK [Enable and start QuickNotes systemd service] ******************************************************************************************************************************************************************
changed: [quicknotes-vm]

RUNNING HANDLER [Restart quicknotes] ********************************************************************************************************************************************************************************
changed: [quicknotes-vm]

PLAY RECAP **********************************************************************************************************************************************************************************************************
quicknotes-vm              : ok=8    changed=8    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   


-->> Endpoint Verification:
curl -s http://localhost:18080/health && echo ""
{"notes":4,"status":"ok"}

curl -s http://localhost:18080/notes && echo ""
[{"id":4,"title":"Endpoint cheat-sheet","body":"GET /notes  GET /notes/{id}  POST /notes  DELETE /notes/{id}  GET /health  GET /metrics","created_at":"2026-01-15T10:15:00Z"},{"id":1,"title":"Welcome to QuickNotes","body":"This is the project you'll containerize, deploy, monitor, and harden across all 10 labs.","created_at":"2026-01-15T10:00:00Z"},{"id":2,"title":"Read app/main.go first","body":"Start by understanding the entry point — env vars, signal handling, graceful shutdown.","created_at":"2026-01-15T10:05:00Z"},{"id":3,"title":"DevOps mantra","body":"If it hurts, do it more often.","created_at":"2026-01-15T10:10:00Z"}]



## Task 2 — Prove Idempotency + Selective Re-run
### Second Run (changed=0)
ansible-playbook -i ansible/inventory.ini ansible/playbook.yaml

PLAY [Deploy QuickNotes service idempotently] ***********************************************************************************************************************************************************************

TASK [Create dedicated quicknotes system group] *********************************************************************************************************************************************************************
[WARNING]: Platform linux on host quicknotes-vm is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of another Python interpreter could change the meaning of that path. See
https://docs.ansible.com/ansible-core/2.18/reference_appendices/interpreter_discovery.html for more information.
ok: [quicknotes-vm]

TASK [Create dedicated quicknotes system user (no login shell)] *****************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Ensure data directory exists with secure permissions] *********************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Copy QuickNotes static binary] ********************************************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Copy seed.json to data directory] *****************************************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Render QuickNotes systemd service unit] ***********************************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Enable and start QuickNotes systemd service] ******************************************************************************************************************************************************************
ok: [quicknotes-vm]

PLAY RECAP **********************************************************************************************************************************************************************************************************
quicknotes-vm              : ok=7    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0  



### Single Variable Tweak (listen_addr changed, handler fired)
sed -i 's/listen_addr: ":8080"/listen_addr: ":9090"/' ansible/playbook.yaml

ansible-playbook -i ansible/inventory.ini ansible/playbook.yaml

PLAY [Deploy QuickNotes service idempotently] ***********************************************************************************************************************************************************************

TASK [Create dedicated quicknotes system group] *********************************************************************************************************************************************************************
[WARNING]: Platform linux on host quicknotes-vm is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of another Python interpreter could change the meaning of that path. See
https://docs.ansible.com/ansible-core/2.18/reference_appendices/interpreter_discovery.html for more information.
ok: [quicknotes-vm]

TASK [Create dedicated quicknotes system user (no login shell)] *****************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Ensure data directory exists with secure permissions] *********************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Copy QuickNotes static binary] ********************************************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Copy seed.json to data directory] *****************************************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Render QuickNotes systemd service unit] ***********************************************************************************************************************************************************************
changed: [quicknotes-vm]

TASK [Enable and start QuickNotes systemd service] ******************************************************************************************************************************************************************
ok: [quicknotes-vm]

RUNNING HANDLER [Restart quicknotes] ********************************************************************************************************************************************************************************
changed: [quicknotes-vm]

PLAY RECAP **********************************************************************************************************************************************************************************************************
quicknotes-vm              : ok=8    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


### Dry-Run Diff Preview (--check --diff)
sed -i 's/listen_addr: ":9090"/listen_addr: ":8080"/' ansible/playbook.yaml

vika@vika:~/Downloads/DevOps-Intro$ ansible-playbook -i ansible/inventory.ini ansible/playbook.yaml --check --diff

PLAY [Deploy QuickNotes service idempotently] ***********************************************************************************************************************************************************************

TASK [Create dedicated quicknotes system group] *********************************************************************************************************************************************************************
[WARNING]: Platform linux on host quicknotes-vm is using the discovered Python interpreter at /usr/bin/python3.12, but future installation of another Python interpreter could change the meaning of that path. See
https://docs.ansible.com/ansible-core/2.18/reference_appendices/interpreter_discovery.html for more information.
ok: [quicknotes-vm]

TASK [Create dedicated quicknotes system user (no login shell)] *****************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Ensure data directory exists with secure permissions] *********************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Copy QuickNotes static binary] ********************************************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Copy seed.json to data directory] *****************************************************************************************************************************************************************************
ok: [quicknotes-vm]

TASK [Render QuickNotes systemd service unit] ***********************************************************************************************************************************************************************
--- before: /etc/systemd/system/quicknotes.service
+++ after: /home/vika/.ansible/tmp/ansible-local-821118jnyl3ox/tmpq5ndcnb_/quicknotes.service.j2
@@ -8,7 +8,7 @@
 User=quicknotes
 Group=quicknotes
 WorkingDirectory=/var/lib/quicknotes
-Environment="ADDR=:9090"
+Environment="ADDR=:8080"
 Environment="DATA_PATH=/var/lib/quicknotes/notes.json"
 Environment="SEED_PATH=/var/lib/quicknotes/seed.json"
 ExecStart=/usr/local/bin/quicknotes

changed: [quicknotes-vm]

TASK [Enable and start QuickNotes systemd service] ******************************************************************************************************************************************************************
ok: [quicknotes-vm]

RUNNING HANDLER [Restart quicknotes] ********************************************************************************************************************************************************************************
changed: [quicknotes-vm]

PLAY RECAP **********************************************************************************************************************************************************************************************************
quicknotes-vm              : ok=8    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


## Bonus Task 
### Artifacts (local-inventory.ini, ansible-pull.service, ansible-pull.timer)

---- ansible/local-inventory.ini ----
[quicknotes_servers]
127.0.0.1 ansible_connection=local


---- ansible/ansible-pull.service ----
[Unit]
Description=GitOps auto-converge QuickNotes via ansible-pull
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/ansible-pull -U [https://github.com/novikhasiregar/DevOps-Intro.git](https://github.com/novikhasiregar/DevOps-Intro.git) -C feature/lab7 -d /opt/devops-intro-pull -i /opt/devops-intro-pull/ansible/local-inventory.ini ansible/playbook.yaml


---- ansible/ansible-pull.timer ----
[Unit]
Description=Run ansible-pull every 5 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
Unit=ansible-pull.service

[Install]
WantedBy=timers.target


### Timer Status, Journal Logs & Convergence Timeline
-->> Timer Output : 
ssh -i "$KEY" -o StrictHostKeyChecking=no vagrant@"${HOST}" 'systemctl list-timers | grep ansible-pull'
-                                - Mon 2026-12-14 09:49:19 UTC       3s ago ansible-pull.timer           ansible-pull.service

-->> Pull Run Log :
ssh -i "$KEY" -o StrictHostKeyChecking=no vagrant@"${HOST}" '
  sudo journalctl -u ansible-pull.service -n 25 --no-pager &&
  grep ADDR /etc/systemd/system/quicknotes.service
'
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: [WARNING]: Could not match supplied host pattern, ignoring: quicknotes-vm
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: PLAY [Deploy QuickNotes service idempotently] **********************************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: TASK [Create dedicated quicknotes system group] ********************************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: ok: [127.0.0.1]
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: TASK [Create dedicated quicknotes system user (no login shell)] ****************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: ok: [127.0.0.1]
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: TASK [Ensure data directory exists with secure permissions] ********************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: ok: [127.0.0.1]
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: TASK [Copy QuickNotes static binary] *******************************************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: ok: [127.0.0.1]
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: TASK [Copy seed.json to data directory] ****************************************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: ok: [127.0.0.1]
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: TASK [Render QuickNotes systemd service unit] **********************************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: changed: [127.0.0.1]
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: TASK [Enable and start QuickNotes systemd service] *****************************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: ok: [127.0.0.1]
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: RUNNING HANDLER [Restart quicknotes] *******************************************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: changed: [127.0.0.1]
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: PLAY RECAP *********************************************************************
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: 127.0.0.1                  : ok=8    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: Starting Ansible Pull at 2026-12-14 09:54:21
Dec 14 09:54:30 quicknotes-vm ansible-pull[6241]: /usr/bin/ansible-pull -U https://github.com/novikhasiregar/DevOps-Intro.git -C feature/lab7 -d /opt/devops-intro-pull -i /opt/devops-intro-pull/ansible/local-inventory.ini ansible/playbook.yaml
Dec 14 09:54:30 quicknotes-vm systemd[1]: ansible-pull.service: Deactivated successfully.
Dec 14 09:54:30 quicknotes-vm systemd[1]: Finished ansible-pull.service - GitOps auto-converge QuickNotes via ansible-pull.
Dec 14 09:54:30 quicknotes-vm systemd[1]: ansible-pull.service: Consumed 6.678s CPU time, 139.4M memory peak, 0B memory swap peak.
Environment="ADDR=:8081"


Convergence Timeline:
- Git commit & push timestamp: 2026-12-14 09:50:41 UTC
- Next systemd timer trigger: 2026-12-14 09:54:21
- State reconciled in VM: Dec 14 09:54:30