<p align="center">
  <img src="assets/corex-logo.svg" alt="Corex logo: a hexagon linked to four smaller nodes" width="168">
</p>

<h1 align="center">Corex</h1>

<p align="center">
  A 3-node SLURM HPC platform, built entirely from code:<br>
  fair-share between teams, quotas, MPI, a web portal and live monitoring.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Vagrant-VirtualBox-2563EB?logo=vagrant&logoColor=white" alt="Vagrant and VirtualBox">
  <img src="https://img.shields.io/badge/Ansible-8%20roles-EE0000?logo=ansible&logoColor=white" alt="Ansible, 8 roles">
  <img src="https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu 22.04">
  <img src="https://img.shields.io/badge/SLURM-21.08-0B7285" alt="SLURM 21.08">
  <img src="https://img.shields.io/badge/slurmdbd-MariaDB-003545?logo=mariadb&logoColor=white" alt="slurmdbd with MariaDB">
  <img src="https://img.shields.io/badge/Open%20MPI-4.1-6F42C1" alt="Open MPI 4.1">
  <img src="https://img.shields.io/badge/Open%20OnDemand-4.1-1F6FB2" alt="Open OnDemand 4.1">
  <img src="https://img.shields.io/badge/Grafana-%2B%20Prometheus-F46800?logo=grafana&logoColor=white" alt="Grafana and Prometheus">
  <a href="https://github.com/Chaksterr/Corex/actions/workflows/ci.yml"><img src="https://github.com/Chaksterr/Corex/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

<p align="center">
  <a href="#a-busy-afternoon">Scenario</a>
  ·
  <a href="#architecture">Architecture</a>
  ·
  <a href="#the-components">Components</a>
  ·
  <a href="#fair-share-and-quotas">Fair-share</a>
  ·
  <a href="#screenshots">Screenshots</a>
  ·
  <a href="#local-setup">Local setup</a>
  ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

<br>

One controller and two compute nodes run as VirtualBox VMs. Vagrant creates
them and eight Ansible roles configure them. The controller schedules jobs
with `slurmctld`, records every job in MariaDB through `slurmdbd`, and shares
`/shared` over NFS. The compute nodes run the jobs with `slurmd`, and MUNGE
signs every message between the three machines. Two teams share the cluster
under fair-share priority and QOS limits. Users work from the browser through
Open OnDemand, and a Grafana dashboard shows the queue live.

> **Subject:** setting up a platform to manage and schedule HPC compute
> resources with SLURM.

## A busy afternoon

Four people use the cluster: `ahmed` and `yassine` from the team `lab-ai`,
`ali` and `karim` from `lab-devops`. The cluster has 4 CPUs, 2 on each node.
They all submit at the same time.

<p align="center">
  <img src="assets/scenario.svg" alt="Three panels. 4 CPUs are full and 21 jobs wait. Fair-share gives ali of lab-devops priority 10000 and ahmed of lab-ai priority 2000, so ali starts first. yassine is limited to 2 running jobs and 3 wait with QOSMaxJobsPerUserLimit." width="900">
</p>

| Moment | What the cluster does |
|---|---|
| Everyone submits | The 4 CPUs are full (100 %) and 21 jobs wait in the queue. |
| `lab-ai` already ran a lot | `ahmed` gets priority **2000**. `ali` has used nothing and gets **10000**, so `ali` starts first. |
| `yassine` submits an array of 5 | Only 2 run. The other 3 wait with the reason `QOSMaxJobsPerUserLimit`, even when CPUs are free. |
| Someone needs more power | `srun` or `sbatch` with MPI splits one program over both nodes. Computing π on 4 processes is **3.5×** faster than on 1. |

The Grafana dashboard shows the full CPUs and the waiting jobs, and the Open
OnDemand portal shows the queue by user. The numbers come from this cluster. Details are in
[Fair-share and quotas](#fair-share-and-quotas) and
[MPI across two nodes](#mpi-across-two-nodes).

## At a glance

<p align="center">
  <img src="assets/architecture.gif" alt="Animated diagram, How Corex Runs an HPC Cluster from Code: Vagrant, VirtualBox and Ansible build a 3-node SLURM cluster: fair-share, quotas, MPI, monitoring." width="900">
</p>

This animation follows one job through the cluster. A researcher submits it from the Open OnDemand portal, slurmctld queues it with fair-share between teams, and the quota check decides whether it runs now or waits. The compute nodes run it on shared NFS storage, while slurmdbd records it and Prometheus and Grafana watch the nodes. Vagrant, VirtualBox and Ansible build all of it with one `vagrant up`. The detailed layout is in the next section.

## Architecture

<p align="center">
  <img src="assets/architecture.svg" alt="Corex architecture: a browser reaches Open OnDemand and Grafana on slurm-master. slurm-master runs slurmctld, slurmdbd with MariaDB, the NFS server, Prometheus and Grafana, and shares /shared over NFS with two compute nodes that run slurmd. MUNGE signs every message." width="900">
</p>

| VM | IP | RAM | Runs |
|---|---|---|---|
| **slurm-master** | 192.168.56.10 | 3 GB | `slurmctld`, `slurmdbd` + MariaDB, NFS server, MUNGE, Open OnDemand, Prometheus, Grafana |
| **slurm-node1** | 192.168.56.11 | 1.5 GB | `slurmd`, NFS client, MUNGE, node-exporter |
| **slurm-node2** | 192.168.56.12 | 1.5 GB | `slurmd`, NFS client, MUNGE, node-exporter |

Each VM has 2 CPUs. `slurm.conf` is generated from the real CPUs and RAM of
each node, so the numbers always match the machines.

**Users and teams.** The same UID is used on every VM. The lab password is
`Corex2026!`.

| Team | Users | Limit |
|---|---|---|
| `lab-ai` | `ahmed`, `yassine` | `yassine`: max 2 running jobs (QOS `limited`) |
| `lab-devops` | `ali`, `karim` | none |

## The components

| Component | Role in the cluster |
|---|---|
| **MUNGE** | One shared secret key. Every SLURM message is signed and checked. |
| **NFS** | `/shared` lives on the master and is mounted on the nodes, so jobs read and write the same files everywhere. |
| **slurmctld / slurmd** | The scheduler keeps the queue and sends each job to a free CPU on a node. |
| **slurmdbd + MariaDB** | Records every job: user, team, node, duration. |
| **Fair-share + QOS** | The team that used less goes first. A QOS caps how many jobs a user runs at once. |
| **Open MPI** | One program split into processes that run on both nodes. |
| **Open OnDemand** | A web portal. Users log in, submit jobs, follow them and open their files from the browser. |
| **Prometheus + Grafana** | Live charts of jobs, CPUs, memory and team usage. |

| Partition | Time limit | Default |
|---|---|---|
| `debug` | 30 minutes | yes |
| `long` | 1 day | no |

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Open OnDemand dashboard</b><br>
      One web entry point. Log in with a Linux account (PAM over HTTPS).<br><br>
      <img src="screenshots/ood-dashboard.png" alt="Open OnDemand dashboard">
    </td>
    <td width="50%" valign="top">
      <b>Files in the browser</b><br>
      The folder <code>/shared/ahmed</code>, with job and MPI results written by the compute nodes.<br><br>
      <img src="screenshots/ood-files.png" alt="Open OnDemand file browser showing /shared/ahmed">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Job Composer</b><br>
      A job made from the default template and submitted to SLURM as job <code>86</code>.<br><br>
      <img src="screenshots/ood-job-composer.png" alt="Open OnDemand Job Composer with a submitted job">
    </td>
    <td width="50%" valign="top">
      <b>Active Jobs</b><br>
      The web version of <code>squeue</code>: jobs of the 4 users, with team, partition and state.<br><br>
      <img src="screenshots/ood-active-jobs.png" alt="Open OnDemand Active Jobs list">
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <b>Live SLURM monitoring in Grafana</b><br>
      4 CPUs full, 21 jobs waiting, and fair-share at work: <code>lab-devops</code> runs first because <code>lab-ai</code> used more before.<br><br>
      <img src="screenshots/grafana-dashboard.png" alt="Grafana SLURM dashboard with CPUs allocated, pending jobs and running jobs per team">
    </td>
  </tr>
</table>

## Local setup

| | |
|---|---|
| Host | 8 GB RAM minimum (the VMs use about 6 GB) and 4 CPU threads with virtualization on |
| Software | VirtualBox 7, Vagrant 2.4, Ansible with the collections in [`ansible/requirements.yml`](ansible/requirements.yml) (`ansible.posix`, `community.general`) |
| Box | `vagrant box add bento/ubuntu-22.04 --provider virtualbox` |

**1. Create and configure the cluster** (10 to 20 minutes the first time):

```bash
git clone git@github.com:Chaksterr/Corex.git
cd Corex
vagrant up
```

Vagrant creates the 3 VMs, then runs the Ansible playbook on all of them. The
recap must show `failed=0` for each VM.

**2. Check that it works**, from `ansible/`:

```bash
ansible cluster -m ping
ansible slurm-master -a "sinfo"
```

```
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
debug*       up      30:00      2   idle slurm-node[1-2]
long         up 1-00:00:00      2   idle slurm-node[1-2]
```

**3. Open the web interfaces:**

| Service | Address | Login |
|---|---|---|
| Open OnDemand | https://192.168.56.10 | a user, for example `ahmed` / `Corex2026!`. Accept the self-signed certificate. |
| Grafana | http://192.168.56.10:3000 | none needed to view |

To run one part only, use its tag:

```bash
ansible-playbook site.yml --tags slurm
```

## Using the cluster

Log in as a user and work in the shared folder:

```bash
vagrant ssh slurm-master
sudo -iu ahmed
cd /shared/ahmed
```

A job script, `job.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=hello
#SBATCH --mem=100M
#SBATCH --time=00:02:00
#SBATCH --output=hello_%j.txt

echo "Hello from $(hostname), I am $(whoami)"
sleep 30
```

| Command | What it does |
|---|---|
| `sbatch job.sh` | Submit the job. `hello_<id>.txt` appears in `/shared/ahmed`. |
| `sbatch --array=1-10 job.sh` | 10 jobs at once: 4 run (2 nodes × 2 CPUs), 6 wait. |
| `squeue` | The queue (`R` running, `PD` pending, with the reason). |
| `srun -N2 hostname` | Run a command on both nodes now. |
| `sbatch --partition=long job.sh` | Use the `long` partition (1 day max instead of 30 minutes). |
| `scancel <id>` | Cancel a job. |
| `sacct -a` | History of every job, from the database. |

## Fair-share and quotas

**Fair-share.** After `ahmed` (lab-ai) used the cluster, a new job from `ali`
(lab-devops) gets a much higher priority, so it starts first:

| User | Team | Priority (`sprio`) |
|---|---|---|
| ahmed | lab-ai (used a lot) | 2000 |
| ali | lab-devops (used nothing) | **10000**, runs first |

**Quota.** `yassine` is held at 2 running jobs even when CPUs are free:

```
JOBID     USER     ST  REASON
17_1      yassine  R   None
17_2      yassine  R   None
17_[3-5]  yassine  PD  QOSMaxJobsPerUserLimit
```

Check it with `sprio`, `sshare -a` and `sacctmgr show qos`.

## MPI across two nodes

```bash
sbatch /shared/examples/mpi_hello.sh
```

```
Hello from rank 0 of 4 on slurm-node1
Hello from rank 1 of 4 on slurm-node1
Hello from rank 2 of 4 on slurm-node2
Hello from rank 3 of 4 on slurm-node2
```

`mpi_pi.sh` computes π with 1 billion steps:

| Processes | Nodes | Time | Speedup |
|---|---|---|---|
| 1 | 1 | 0.98 s | 1× |
| 2 | 1 | 0.49 s | 2× |
| 4 | 2 | 0.28 s | **3.5×** |

## Web portal (Open OnDemand)

Open OnDemand is a website where users work with the cluster **without the
command line**. It does not schedule anything itself. It runs `sbatch`,
`squeue` and `scancel` **as the logged-in user**, so fair-share, QOS limits and
accounting apply exactly as in a terminal.

```
Browser ──HTTPS──► Apache (login with the Linux password, PAM)
                     └─► a small web server for that user only
                           └─► sbatch / squeue / scancel ──► slurmctld ──► slurmd on the nodes
```

| In the portal | Same as |
|---|---|
| Files | `ls`, `nano`, `scp` |
| Jobs → Job Composer → Submit | `sbatch job.sh` |
| Jobs → Active Jobs | `squeue` |
| Active Jobs → bin icon, or Job Composer → Stop | `scancel <id>` |
| Clusters → Corex Shell Access | `ssh` |

<details>
<summary>Step by step: log in, files, Job Composer, Active Jobs, shell</summary>

**1. Log in.** Open **https://192.168.56.10** (plain `http://` redirects
there). The certificate is self-signed, so the browser warns the first time:
click **Advanced → Continue to 192.168.56.10**. Log in with a cluster account,
for example `ahmed` / `Corex2026!`. The top menu has **Files**, **Jobs**,
**Clusters** and **Log Out**.

**2. Files.** **Files → /shared/ahmed** (or **Home Directory**). You can open,
edit, upload and download files, create folders, or open a terminal in the
folder. Results written to `/shared` by the compute nodes show up here.

**3. Job Composer.** **Jobs → Job Composer**.

1. **New Job → From Default Template** creates a job folder with a script
   `main_job.sh`.
2. **Open Editor** changes the script, for example to add
   `#SBATCH --time=00:05:00` or the command to run. **Job Options** sets the
   name and the account.
3. **Submit** queues the job. The status goes from **Queued** to **Running**
   to **Completed**, and the SLURM job ID appears.
4. **Stop** cancels it. **Delete** removes the job folder.

**4. Active Jobs.** **Jobs → Active Jobs** is the web version of `squeue`.
Switch **Your Jobs / All Jobs** at the top right, click **>** on a row for the
details (node, times, working directory), and use the red bin to cancel one of
**your** jobs. You cannot cancel the jobs of other users.

**5. Shell.** **Clusters → Corex Shell Access** opens a terminal on
`slurm-master` as your user. Everything from [Using the cluster](#using-the-cluster)
works there.

</details>

## Monitoring (Grafana)

Open **http://192.168.56.10:3000**. The SLURM dashboard is the home page. It
refreshes every 5 seconds and needs no login to view.

In the screenshot in [Screenshots](#screenshots), the 4 users submitted at the
same time. The 4 CPUs are full and 21 jobs wait. **Running jobs per team**
shows fair-share at work: lab-devops ran first, and lab-ai got the CPUs only
after, because lab-ai had used more before (**Past usage per team**).

| Panel | Tells you |
|---|---|
| Nodes up · Running · Pending · CPUs allocated | The state of the cluster right now |
| Jobs over time | How the queue grows and empties |
| CPU / Memory per node | How busy each machine is |
| Running jobs per team · Past usage per team | Fair-share between `lab-ai` and `lab-devops` |
| Jobs per user | Who uses the cluster |

```
squeue / sinfo / sshare ─► slurm-metrics.sh ─► node-exporter ─► Prometheus ─► Grafana
                           (every 15 s)        (:9100)          (:9090)       (:3000)
```

## Ansible roles

| Role | Tag | Runs on | Does |
|---|---|---|---|
| `common` | `common` | all | `/etc/hosts`, time sync, users with fixed UIDs |
| `munge` | `munge` | all | Creates the key on the master, copies it to the nodes |
| `nfs` | `nfs` | all | The master exports `/shared`, the nodes mount it |
| `slurm` | `slurm` | all | `slurm.conf` from each node's real CPUs and RAM, `slurmctld`, `slurmd` |
| `accounting` | `accounting` | master | MariaDB, `slurmdbd`, teams, users, QOS |
| `mpi` | `mpi` | all | Open MPI and the example programs |
| `monitoring` | `monitoring` | all | node-exporter, SLURM metrics, Prometheus, Grafana |
| `ondemand` | `ondemand` | master | Open OnDemand 4.1 over HTTPS, login with Linux accounts (PAM), cluster `corex`, a Job Composer database per user |

Running the playbook again changes nothing (`changed=0`).

## Configuration

All settings are in [`ansible/group_vars/all.yml`](ansible/group_vars/all.yml).

| Variable | Purpose |
|---|---|
| `users` | Name, UID, team and optional QOS of every account |
| `user_password` | Login password of the 4 users (SSH and Open OnDemand) |
| `slurm_partitions` | Partition names, time limits and the default |
| `slurm_qos` | QOS rules, such as `limited` with `max_jobs_per_user: 2` |
| `slurmdbd_db_*` | Accounting database name, user and password |
| `grafana_admin_password` | Grafana `admin` password |
| `nfs_dir`, `nfs_network` | The shared folder and the network allowed to mount it |
| `ondemand_version` | Open OnDemand release (4.1 is the newest with Ubuntu 22.04 packages) |

To add a user, add a line to `users:`, for example
`{ name: sara, id: 2005, team: lab-ai }`, then run `ansible-playbook site.yml`.

The lab passwords are in clear text in this file. They are for a local lab only
(see [Limits](#limits)): users `Corex2026!`, Grafana `admin` / `Grafana2026!`,
database `slurm` / `SlurmDb2026!`.

## Verification

Two levels. The first runs in CI on every push. The second runs on your own
cluster.

```bash
cd ansible
ansible-playbook site.yml --syntax-check   # the playbook parses
ansible-lint -p site.yml                   # no lint errors (config: ansible/.ansible-lint)
```

CI (`.github/workflows/ci.yml`) runs both commands on every push to `main` and
every pull request. The style rules that are skipped on purpose are listed in
[`ansible/.ansible-lint`](ansible/.ansible-lint).

After `vagrant up`, check the running cluster from the repository root:

```bash
scripts/verify.sh
```

It checks that both compute nodes are idle, that the QOS `limited` caps a user
at 2 jobs, that both teams exist in accounting, that an MPI job runs 4 ranks,
and that Grafana and Open OnDemand answer. It prints PASS or FAIL for each
check and exits with 1 if any fails. A second `ansible-playbook site.yml`
should end with `changed=0` and `failed=0`.

## Layout

| Path | Contents |
|---|---|
| [`Vagrantfile`](Vagrantfile) | The 3 VMs: names, IPs, RAM, CPUs, and the Ansible provisioner |
| [`ansible/site.yml`](ansible/site.yml) | One play per role, each with a tag |
| [`ansible/inventory.ini`](ansible/inventory.ini) | The groups `controller`, `compute` and `cluster` |
| [`ansible/group_vars/all.yml`](ansible/group_vars/all.yml) | Users, teams, partitions, QOS, passwords |
| [`ansible/roles/`](ansible/roles/) | `common`, `munge`, `nfs`, `slurm`, `accounting`, `mpi`, `monitoring`, `ondemand` |
| [`ansible/roles/mpi/files/`](ansible/roles/mpi/files/) | `mpi_hello` and `mpi_pi`, in C, with their job scripts |
| [`ansible/roles/monitoring/files/`](ansible/roles/monitoring/files/) | The Grafana dashboard and `slurm-metrics.sh` |
| [`scripts/verify.sh`](scripts/verify.sh) | Checks a running cluster: nodes, QOS, teams, MPI, Grafana, portal |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | CI: playbook syntax check and `ansible-lint` |
| [`assets/`](assets/) | Logo, architecture diagram and scenario |
| [`screenshots/`](screenshots/) | Open OnDemand and Grafana screenshots |

## Built with

Vagrant, VirtualBox 7, Ansible, Ubuntu 22.04 (`bento/ubuntu-22.04`), SLURM
21.08, MUNGE, NFS, MariaDB, Open MPI 4.1, Open OnDemand 4.1, Prometheus,
node-exporter and Grafana.

## Troubleshooting

| Problem | Fix |
|---|---|
| `No inventory was parsed` | Run Ansible from `ansible/`. |
| `UNREACHABLE` | A VM is off: `vagrant status`, then `vagrant up`. |
| Node `down` or `drain` | `sudo scontrol update nodename=slurm-node1 state=resume` |
| `Munge decode failed` | `ansible-playbook site.yml --tags munge` |
| Job stays `PD` | Read the reason in `squeue`: `Resources`, `Priority` or `QOSMaxJobsPerUserLimit`. |
| A service fails | `sudo journalctl -u slurmctld -n 50`. Logs are in `/var/log/slurm/`. |
| Grafana shows "No data" | Wait 15 seconds, then check `systemctl status slurm-metrics.timer`. |
| Portal shows the Apache default page | `sudo /opt/ood/ood-portal-generator/sbin/update_ood_portal`, then `sudo systemctl restart apache2` |
| Portal login refused | Check the password with `su - ahmed`. Logs are in `/var/log/apache2/error.log`. |
| Job Composer: "something went wrong" or "change was rejected" | Use **https://**. For one user, delete `~/ondemand/data/sys/myjobs` and run `ansible-playbook site.yml --tags ondemand`. |

## Limits

- The cluster is small on purpose: 3 VMs, 4 CPUs, 1.5 GB of RAM per compute
  node. The MPI speedup is real, but both nodes are VMs on one host, so it says
  little about a real cluster.
- There is one controller. If `slurm-master` stops, the queue, the database,
  the portal and the dashboards stop with it. There is no high availability.
- The passwords are in clear text in `group_vars/all.yml`. They are for a local
  lab. Change them, or move them to Ansible Vault, before any shared use.
- The portal uses a self-signed certificate, and the VMs sit on a VirtualBox
  host-only network. Nothing here is hardened for the internet.
- SLURM 21.08 is the version packaged for Ubuntu 22.04. It is old, and it
  gets no new features.
- Grafana can be viewed without a login. That is convenient for a demo, not for
  production.

## Context

Corex answers one subject: set up a platform that manages and schedules HPC
compute resources with SLURM.
