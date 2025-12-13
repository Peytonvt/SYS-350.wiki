# Milestone 7.2: HyperV Automation

## Overview:
- **Development of PowerShell Automation Script**
- **Implementation of Information Gathering Functions**
- **Creation of VM Management Functions**
- **Interactive Menu System for VM Operations**

## Script Architecture:

### Menu System:
> Interactive console-based menu for function selection
```powershell
function Show-Menu {
    param([string]$title = "Main Menu")
    # Displays 8 function options + Quit
}
```

## Information Gathering Functions:

### Function 1: VM Quick Info (get-data)
> Displays summary view of all VMs with Name, State, and IP Address
```powershell
function get-data {
    $vms = Get-VM | Select-Object Name, State,
        @{Name="IP Address";Expression={
            $ips = (Get-VMNetworkAdapter -VMName $_.Name).IPAddresses
            if ($ips) { $ips -join ", " } else { "N/A" }
        }}
    $vms | Format-Table -AutoSize
}
```
**Output Includes:**
- VM Name
- Power State (Running, Off, etc.)
- IP Addresses (all assigned IPs)

### Function 2: VM Detailed Info (get-info)
> Retrieves 9 detailed properties for a specific VM
```powershell
function get-info {
    param([string]$Name)
    $vm = Get-VM -Name $Name
    # Returns custom object with 9 properties
}
```
**Properties Retrieved:**
1. Name
2. ComputerName (Hyper-V host)
3. State
4. Version
5. Uptime
6. CPU Usage (percentage)
7. Assigned Memory (MB)
8. Startup Memory (MB)
9. Processor Count

## Automation Functions:

### Function 3: Restore Latest Snapshot (restore-snapshot)
> Restores VM to most recent snapshot
```powershell
function restore-snapshot {
    param([string]$Name)
    $latest_snapshot = Get-VMSnapshot -VMName $Name |
        Sort-Object CreationTime -Descending | 
        Select-Object -First 1
    Restore-VMSnapshot -Name $latest_snapshot.Name -VMName $Name
}
```
**Steps:**
1. Searches for all snapshots of specified VM
2. Sorts by creation time (newest first)
3. Prompts for confirmation
4. Restores to latest snapshot

### Function 4: Create Full Clone (clone-vm)
> Creates full clone using differencing disks
```powershell
function clone-vm {
    param(
        [string]$Name,
        [string]$CloneVMName
    )
    # Creates new VM with differencing disk
}
```
**Process:**
1. Verifies source VM exists
2. Shuts down source VM if running
3. Creates differencing VHD from source
4. Creates new VM with same configuration
5. Attaches differencing disk to clone
6. Copies network adapter settings

### Function 5: Set VM Memory (set-memory)
> Adjusts VM memory allocation
```powershell
function set-memory {
    param([string]$Name)
    $memoryGB = Read-Host "Enter memory in GB"
    $memoryBytes = [int64]$memoryGB * 1GB
    Set-VMMemory -VMName $Name -StartupBytes $memoryBytes
}
```
**Configuration:**
- Accepts memory value in GB
- Converts to bytes for Set-VMMemory cmdlet
- Updates VM startup memory

### Function 6: Delete VM from Disk (delete-vm)
> Completely removes VM and associated files
```powershell
function delete-vm {
    param([string]$Name)
    # Removes VM and deletes VHD files
}
```
**Steps:**
1. Verifies VM exists
2. Stops VM if running
3. Prompts for deletion confirmation
4. Removes VM from Hyper-V
5. Deletes all VHD files from disk

### Function 7 & 8

Couldn't complete






