
<b>Step 1: Check the Remote Adapter Details<b/>

Before changing anything, get the remote workstation's network adapter name (InterfaceAlias) or InterfaceIndex.

<b>powershell<b/>

<i>Invoke-Command -ComputerName "WORKSTATION-01" -ScriptBlock {
    Get-NetIPConfiguration
}<i/>

<i>Note the InterfaceAlias (e.g., Ethernet or Wi-Fi) and current network settings.<i/>

<b>Step 2: Set a Static IP Address (and DNS)<b/>

Use the script below to remove the old IP configuration, assign the new static IP, and set the DNS servers. Update the variables at the top to match your network.
powershell
- $Computer = "WORKSTATION-01"
- $Adapter  = "Ethernet"
- $NewIP    = "192.168.1.50"
- $Prefix   = 24                 # 24 = 255.255.255.0
- $Gateway  = "192.168.1.1"
- $DNS      = @("192.168.1.10", "8.8.8.8")

Invoke-Command -ComputerName $Computer -AsJob -ScriptBlock {

    # Remove existing IP and Default Gateway to prevent conflicts
    Remove-NetIPAddress -InterfaceAlias $using:Adapter -AddressFamily IPv4 -Confirm:$false -ErrorAction SilentlyContinue
    Remove-NetRoute -InterfaceAlias $using:Adapter -AddressFamily IPv4 -Confirm:$false -ErrorAction SilentlyContinue

    # Assign the new Static IP and Gateway
    New-NetIPAddress -InterfaceAlias $using:Adapter -IPAddress $using:NewIP -PrefixLength $using:Prefix -DefaultGateway $using:Gateway

    # Set the DNS Servers
    Set-DnsClientServerAddress -InterfaceAlias $using:Adapter -ServerAddresses $using:DNS


<i>Note: The $using: prefix passes your local variables into the remote session.<i/>

Alternative: Switch Back to DHCP

If you need to revert a remote workstation from a static IP back to automatic DHCP addressing, run this instead:
powershell
$Computer = "WORKSTATION-01"
$Adapter  = "Ethernet"

Invoke-Command -ComputerName $Computer -AsJob -ScriptBlock {
    Remove-NetRoute -InterfaceAlias $using:Adapter -AddressFamily IPv4 -Confirm:$false -ErrorAction SilentlyContinue
    Set-NetIPInterface -InterfaceAlias $using:Adapter -Dhcp Enabled
    Set-DnsClientServerAddress -InterfaceAlias $using:Adapter -ResetServerAddresses
}
Use code with caution.

Step 3: Verify the Change

Wait about 5–10 seconds for the network adapter to reset and DNS to update, then test connectivity to the new IP:
powershell
Test-Connection -ComputerName "192.168.1.50" -Count 2



