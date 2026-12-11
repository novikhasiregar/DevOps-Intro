# Lab 5 Submission — Virtualization: QuickNotes in a Vagrant VM

## Task 1 — Vagrant Up + Run QuickNotes Inside

    ### 1.1 `Vagrantfile`
    Vagrant.configure("2") do |config|
    config.vm.box = "bento/ubuntu-24.04"
    config.vm.hostname = "quicknotes-vm"
    config.vm.network "forwarded_port", guest: 8080, host: 18080, host_ip: "127.0.0.1"
    config.vm.synced_folder "./app", "/home/vagrant/app", type: "rsync"

    config.vm.provider "libvirt" do |lv|
        lv.memory = 1024
        lv.cpus = 2
    end

    config.vm.provision "shell", inline: <<-SHELL
        set -e
        GO_VERSION="1.24.5"
        if ! /usr/local/go/bin/go version 2>/dev/null | grep -q "go${GO_VERSION}"; then
        curl -fsSL "[https://go.dev/dl/go$](https://go.dev/dl/go$){GO_VERSION}.linux-amd64.tar.gz" -o /tmp/go.tar.gz
        rm -rf /usr/local/go
        tar -C /usr/local -xzf /tmp/go.tar.gz
        rm -f /tmp/go.tar.gz
        fi
        echo 'export PATH=$PATH:/usr/local/go/bin' > /etc/profile.d/go.sh
        chmod +x /etc/profile.d/go.sh
    SHELL
    end


    ### 1.2 First 10 Lines of vagrant up Output
    Bringing machine 'default' up with 'libvirt' provider...
    [fog][WARNING] Unrecognized arguments: libvirt_ip_command
    ==> default: Box 'bento/ubuntu-24.04' could not be found. Attempting to find and install...
        default: Box Provider: libvirt
        default: Box Version: >= 0
    ==> default: Loading metadata for box 'bento/ubuntu-24.04'
        default: URL: https://vagrantcloud.com/api/v2/vagrant/bento/ubuntu-24.04
    ==> default: Adding box 'bento/ubuntu-24.04' (v202508.03.0) for provider: libvirt (amd64)
        default: Downloading: https://vagrantcloud.com/bento/boxes/ubuntu-24.04/versions/202508.03.0/providers/libvirt/amd64/vagrant.box
    ==> default: Successfully added box 'bento/ubuntu-24.04' (v202508.03.0) for 'libvirt (amd64)'!
    ==> default: Uploading base box image as volume into Libvirt storage...

    ### 1.3 First 10 Lines of vagrant up Output
    -- Inside VM --
    vagrant ssh -c 'curl -s http://localhost:8080/health' && echo ""
    [fog][WARNING] Unrecognized arguments: libvirt_ip_command
    {"notes":0,"status":"ok"}

    -- From Host --
    curl -i http://127.0.0.1:18080/health
    HTTP/1.1 200 OK
    Content-Type: application/json
    Date: Fri, 11 Dec 2026 07:08:44 GMT
    Content-Length: 26

    {"notes":0,"status":"ok"}

    ### 1.4 Design Question 
    a) Synced folders: I chose rsync because it works natively across hypervisors (including libvirt/KVM) without requiring VirtualBox Guest Additions or host kernel modules. The trade-off is that rsync performs a one-way sync from host to guest only during vagrant up, vagrant reload, or vagrant rsync, rather than real-time bidirectional file synchronization.

    b) Network mode & 127.0.0.1 binding: The VM uses NAT networking (the Vagrant default, backed by libvirt's private NAT network 192.168.121.0/24) with host port forwarding. Binding the forwarded port strictly to 127.0.0.1:18080 instead of using a Bridged interface ensures the unauthenticated QuickNotes service is reachable only from the local host machine and is not exposed to external devices on the local LAN/Wi-Fi.

    c) Provisioning option: I chose the shell provisioner because installing a single precompiled Go tarball requires only a few deterministic bash commands with zero external dependencies on the host (unlike Ansible, Puppet, or Chef, which add setup overhead for a single-package bootstrap).

    d) Pinning Go 1.24.5 instead of 1.24: Pinning to an exact patch release (1.24.5) guarantees deterministic, reproducible builds across different machines and time periods, preventing unexpected compiler behavior changes or regressions when a newer 1.24.x patch is released.


## Task 2 - Snapshots: Save, Break, Restore
-- Save --
vika@vika:~/Downloads/DevOps-Intro$ vagrant snapshot save clean-go-state
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
==> default: Snapshotting the machine as 'clean-go-state'...
==> default: Snapshot saved! You can restore the snapshot at any time by
==> default: using `vagrant snapshot restore`. You can delete it using
==> default: `vagrant snapshot delete`.


-- Verify --
vika@vika:~/Downloads/DevOps-Intro$ vagrant snapshot list
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
==> default: 
clean-go-state


-- Break --
vika@vika:~/Downloads/DevOps-Intro$ vagrant ssh -c 'sudo rm -rf /usr/local/go'
[fog][WARNING] Unrecognized arguments: libvirt_ip_command


-- Verify --
vika@vika:~/Downloads/DevOps-Intro$ vagrant ssh -c 'go version' || true
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
bash: line 1: go: command not found


-- Restore --
vika@vika:~/Downloads/DevOps-Intro$ time vagrant snapshot restore clean-go-state
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
==> default: Restoring the snapshot 'clean-go-state'...
real    0m6.569s
user    0m1.302s
sys     0m0.176s


-- Verify --
vika@vika:~/Downloads/DevOps-Intro$ vagrant ssh -c 'go version'
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
go version go1.24.5 linux/amd64

