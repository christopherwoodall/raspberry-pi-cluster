<p>
  <br>
  <h1 align="center">
    <a href="https://github.com/christopherwoodall/raspberry-pi-cluster">
      RPi Cluster
    </a>
  </h1>
  <h3 align="center">
    Under Construction
  </h3>
</p>

<h4 align="center">Tools for Deploying a Raspberry Pi Cluster.</h4>

<p align="center">
  <a href="#about">About</a> •
  <a href="#installation">Installation</a> •
  <a href="#features">Features</a> •
  <a href="#demo">Demo</a>
</p>

---

## About

This project contains a series of Ansible Playbooks, as well as BASH, Python, and other relevant tools to kick off the deployment of a Raspberry Pi cluster.

You're management IP will be assigned by a local wifi enabled router. In order to access the cluster and worker nodes you will be using the "controller" as a bastion host. Cluster hosts will be assigned an IP in the 10.0.0.0/24 network.


## Controller Installation
### Step 1
Install Ubuntu on your Raspberry Pi, setting the username and password to `ubuntu`.

The first node you configure is the controller. You are not expected to pre-build a bootable SD card image for every worker; install Ubuntu on the controller, connect it to your local Wi-Fi management network, and then add workers through the inventory. The controller is the bastion host used to reach worker nodes on the cluster network.

For local testing you can use the `ubuntu` user and password shown in the examples. Do not commit a real password to `ansible/inventory/inventory.yml`. Instead, set an environment variable before running the playbooks:

```bash
export CLUSTER_SSH_PASSWORD="my-secret-password"
```

You can reference that environment variable in your local inventory with:

```yaml
ansible_pass: "{{ lookup('env', 'CLUSTER_SSH_PASSWORD') | default('ubuntu') }}"
```

### Step 2
Connect you're Pi to a local Wifi network. We will be using this as a management interface.

### Step 3
Find the management IP assigned to your controller by your local router/DHCP provider. Update the `controller` host in [`inventory.yml`](https://github.com/christopherwoodall/raspberry-pi-cluster/blob/main/ansible/inventory/inventory.yml) so `ip`, `access_ip`, and `ansible_host` all match that management IP.

### Adding Workers

1. Install the same Ubuntu image and matching SSH credentials on the worker Raspberry Pis.
2. Connect each worker to the cluster Ethernet network managed by the controller.
3. Add each worker to `ansible/inventory/inventory.yml` under the `cluster` group, using the hostname/IP assigned on the cluster network.
4. Re-run the relevant Ansible playbooks from the repository root, or use the Discover playbooks where available to locate nodes and update the inventory.

### Step 4
In the root of the repository run the following command:
```
$ make run
```


## Features


## Demo
### Deployment
![screencast](docs/assets/screencast-deploy.gif)

### Tools
![screencast](docs/assets/screencast-tools.gif)
