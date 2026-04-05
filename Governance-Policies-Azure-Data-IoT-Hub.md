# IoT Hub
Governance policies for Iot Hub

**Domain:** `azure-data`

### Patterns

<table>
<thead>
<tr><th>Name</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>IoT Hub Standard with private endpoint and DPS</td><td>Production IoT Hub with Entra auth, private endpoints, and device provisioning</td></tr>
</tbody>
</table>

### Anti-Patterns

<table>
<thead>
<tr><th>Description</th><th>Instead</th></tr>
</thead>
<tbody>
<tr><td>Do not expose IoT Hub to the public internet</td><td>Disable public access and use private endpoints</td></tr>
<tr><td>Do not use symmetric keys for large device fleets</td><td>Use X.509 certificates with Device Provisioning Service</td></tr>
</tbody>
</table>

### References

- [IoT Hub documentation](https://learn.microsoft.com/azure/iot-hub/iot-concepts-and-iot-hub)
- [IoT Hub security](https://learn.microsoft.com/azure/iot-hub/iot-hub-security-overview)

<hr />

### Checks (3)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Severity</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#AZ-IOT-001">AZ-IOT-001</a></td><td>Required</td><td>Deploy IoT Hub with Standard tier, managed identity, TLS 1.2, and public access disabled</td></tr>
<tr><td><a href="#AZ-IOT-002">AZ-IOT-002</a></td><td>Required</td><td>Use X.509 certificates or TPM attestation for device authentication</td></tr>
<tr><td><a href="#AZ-IOT-003">AZ-IOT-003</a></td><td>Recommended</td><td>Enable diagnostic settings for IoT Hub operations and device telemetry</td></tr>
</tbody>
</table>

<hr />

## AZ-IOT-001
Deploy IoT Hub with Standard tier, managed identity, TLS 1.2, and public access disabled

**Severity:** Required  
**Rationale:** Standard tier supports cloud-to-device messaging and routing; managed identity eliminates connection strings  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Devices/IotHubs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Network/privateEndpoints</td><td>pe-iothub</td><td>Private endpoint for IoT Hub with groupId 'iotHub'</td></tr>
<tr><td>Microsoft.Network/privateDnsZones</td><td>privatelink.azure-devices.net</td><td>Private DNS zone for IoT Hub private endpoint resolution</td></tr>
<tr><td>Microsoft.Devices/provisioningServices</td><td>dps</td><td>Device Provisioning Service for automated X.509 device enrollment</td></tr>
<tr><td>Microsoft.Insights/diagnosticSettings</td><td>diag-iothub</td><td>Diagnostic settings routing connection, telemetry, and routing logs to Log Analytics</td></tr>
</tbody>
</table>

<hr />

## AZ-IOT-002
Use X.509 certificates or TPM attestation for device authentication

**Severity:** Required  
**Rationale:** Symmetric keys are less secure and harder to rotate at scale; X.509 provides stronger device identity  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Devices/IotHubs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.Devices/IotHubs</td><td>iot-hub</td><td>Parent IoT Hub that the DPS enrollment connects to</td></tr>
<tr><td>Microsoft.KeyVault/vaults</td><td>kv-certs</td><td>Key Vault storing X.509 CA certificates for device authentication</td></tr>
</tbody>
</table>

<hr />

## AZ-IOT-003
Enable diagnostic settings for IoT Hub operations and device telemetry

**Severity:** Recommended  
**Rationale:** Monitor device connections, message routing, and error rates for operational visibility  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Devices/IotHubs

### Companion Resources

<table>
<thead>
<tr><th>Resource</th><th>Name</th><th>Purpose</th></tr>
</thead>
<tbody>
<tr><td>Microsoft.OperationalInsights/workspaces</td><td>log-analytics</td><td>Log Analytics workspace as destination for IoT Hub diagnostic logs</td></tr>
</tbody>
</table>

<hr />
