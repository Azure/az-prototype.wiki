# IoT Hub
Governance policies for Iot Hub

**Domain:** `azure-data`

### Patterns

| Name | Description |
| ---- | ----------- |
| IoT Hub Standard with private endpoint and DPS | Production IoT Hub with Entra auth, private endpoints, and device provisioning |

### Anti-Patterns

| Description | Instead |
| ----------- | ------- |
| Do not expose IoT Hub to the public internet | Disable public access and use private endpoints |
| Do not use symmetric keys for large device fleets | Use X.509 certificates with Device Provisioning Service |

### References

- [IoT Hub documentation](https://learn.microsoft.com/azure/iot-hub/iot-concepts-and-iot-hub)
- [IoT Hub security](https://learn.microsoft.com/azure/iot-hub/iot-hub-security-overview)

<hr />

### Checks (3)

| Check | Severity | Description |
| ----- | -------- | ----------- |
| <span style="text-wrap:nowrap;">[AZ-IOT-001](#AZ-IOT-001)</span> | Required | Deploy IoT Hub with Standard tier, managed identity, TLS 1.2, and public access disabled |
| <span style="text-wrap:nowrap;">[AZ-IOT-002](#AZ-IOT-002)</span> | Required | Use X.509 certificates or TPM attestation for device authentication |
| <span style="text-wrap:nowrap;">[AZ-IOT-003](#AZ-IOT-003)</span> | Recommended | Enable diagnostic settings for IoT Hub operations and device telemetry |

<hr />

## AZ-IOT-001
Deploy IoT Hub with Standard tier, managed identity, TLS 1.2, and public access disabled

**Severity:** Required  
**Rationale:** Standard tier supports cloud-to-device messaging and routing; managed identity eliminates connection strings  
**Agents:** `terraform-agent, bicep-agent, cloud-architect`

### Targets

- Microsoft.Devices/IotHubs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateEndpoints</span> | <span style="text-wrap:nowrap;">pe-iothub</span> | Private endpoint for IoT Hub with groupId 'iotHub' |
| <span style="text-wrap:nowrap;">Microsoft.Network/privateDnsZones</span> | <span style="text-wrap:nowrap;">privatelink.azure-devices.net</span> | Private DNS zone for IoT Hub private endpoint resolution |
| <span style="text-wrap:nowrap;">Microsoft.Devices/provisioningServices</span> | <span style="text-wrap:nowrap;">dps</span> | Device Provisioning Service for automated X.509 device enrollment |
| <span style="text-wrap:nowrap;">Microsoft.Insights/diagnosticSettings</span> | <span style="text-wrap:nowrap;">diag-iothub</span> | Diagnostic settings routing connection, telemetry, and routing logs to Log Analytics |

<hr />

## AZ-IOT-002
Use X.509 certificates or TPM attestation for device authentication

**Severity:** Required  
**Rationale:** Symmetric keys are less secure and harder to rotate at scale; X.509 provides stronger device identity  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, app-developer, csharp-developer, python-developer`

### Targets

- Microsoft.Devices/IotHubs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.Devices/IotHubs</span> | <span style="text-wrap:nowrap;">iot-hub</span> | Parent IoT Hub that the DPS enrollment connects to |
| <span style="text-wrap:nowrap;">Microsoft.KeyVault/vaults</span> | <span style="text-wrap:nowrap;">kv-certs</span> | Key Vault storing X.509 CA certificates for device authentication |

<hr />

## AZ-IOT-003
Enable diagnostic settings for IoT Hub operations and device telemetry

**Severity:** Recommended  
**Rationale:** Monitor device connections, message routing, and error rates for operational visibility  
**Agents:** `terraform-agent, bicep-agent, cloud-architect, monitoring-agent`

### Targets

- Microsoft.Devices/IotHubs

### Companion Resources

| Resource | Name | Purpose |
| -------- | ---- | ------- |
| <span style="text-wrap:nowrap;">Microsoft.OperationalInsights/workspaces</span> | <span style="text-wrap:nowrap;">log-analytics</span> | Log Analytics workspace as destination for IoT Hub diagnostic logs |

<hr />
