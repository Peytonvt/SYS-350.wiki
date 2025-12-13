<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Milestone 7: Hyper-V Linked Clones and Automation</h1>
<h2>Overview:</h2>
<ul>
<li><strong>Create a Base VM (Parent Disk)</strong></li>
<li><strong>Configure Read-Only Permissions for Parent Disk</strong></li>
<li><strong>Create Linked Clones Using Differencing Disks</strong></li>
<li><strong>Automate VM Deployment with PowerShell</strong></li>
</ul>
<h2>VM Configuration Table:</h2>
<blockquote>
<p>Always disable Secure Boot for Linux VMs on Hyper-V</p>
</blockquote>

VM Config | Base Image | Linked Clone
-- | -- | --
CPU | 2 Cores | 4 Cores
RAM | 2GB | 4GB
Network | HyperV-WAN | HyperV-WAN
OS | Ubuntu | Rocky Linux


<h2>Understanding Linked Clones:</h2>
<p>Linked clones are useful for rapid VM deployment when most of the OS disk can remain static. They work by creating a parent disk that remains read-only, while child VMs use differencing disks that only store changes from the parent.</p>
<h3>Key Concepts:</h3>
<ul>
<li><strong>Parent Disk</strong>: Base VM configured with necessary software, set to read-only</li>
<li><strong>Child Disk</strong>: Differencing disk that references the parent and stores only changes</li>
<li><strong>Space Efficiency</strong>: Child disks are very small initially, growing only as changes are made</li>
</ul>
<h2></h2>
<h2>Creating the Parent Disk:</h2>
<h3>Base VM Setup:</h3>
<ol>
<li>Create a new VM in Hyper-V with desired configuration</li>
<li>Install the OS from ISO (available at internal repository)</li>
<li>Configure network adapter to HyperV-WAN</li>
<li><strong>Disable Secure Boot</strong> in firmware settings</li>
</ol>
<h3>Baseline the VM:</h3>
<p>Use the sealing script to prepare the base image:</p>
<pre><code class="language-bash"># Hyper-V Ubuntu Sealer Script
# Cleans logs, histories, and prepares VM for cloning
</code></pre>
<h3>Create Checkpoint:</h3>
<p>Take a checkpoint (snapshot) of the VM before proceeding:</p>
<ul>
<li>Power off the VM</li>
<li>Right-click VM → Checkpoint</li>
<li>This creates a recovery point for the base image</li>
</ul>
<h3>Set Parent Disk to Read-Only:</h3>

