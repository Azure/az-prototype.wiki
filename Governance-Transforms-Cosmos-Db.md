# Cosmos Db
Automatic corrections for Cosmos DB ARM schema fabrications

**Domain:** `data`

<hr />

### Checks (2)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#TFM-CDB-001">TFM-CDB-001</a></td><td>Replace capacityMode with EnableServerless capability</td></tr>
<tr><td><a href="#TFM-CDB-002">TFM-CDB-002</a></td><td>Inject backupPolicy for serverless Cosmos DB accounts</td></tr>
</tbody>
</table>

<hr />

## TFM-CDB-001
Replace capacityMode with EnableServerless capability

**Rationale:** The Cosmos DB ARM schema does not have a capacityMode property. Setting it is silently ignored and serverless mode is not activated. The correct pattern uses capabilities with EnableServerless.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<ul><li>Microsoft.DocumentDB/databaseAccounts</li></ul>

**Type:** Regex  
**Search:** `'capacityMode\s*=\s*"[Ss]erverless"'`  
**Replace:** `'capabilities = [{ name = "EnableServerless" }]'`  


<hr />

## TFM-CDB-002
Inject backupPolicy for serverless Cosmos DB accounts

**Rationale:** Serverless Cosmos DB accounts require backupPolicy.type = Continuous. ARM rejects Periodic for serverless, and omitting backupPolicy entirely causes undefined behavior on some API versions.  
**Agents:** `terraform-agent, bicep-agent`

### Targets

<ul><li>Microsoft.DocumentDB/databaseAccounts</li></ul>

**Type:** Regex  
**Search:** `'(capabilities\s*=\s*\[\s*\{\s*name\s*=\s*"EnableServerless"\s*\}\s*\])(?!\s*\n\s*backupPolicy)'`  
**Replace:** `'\1
backupPolicy = {
  type = "Continuous"
  continuousModeProperties = {
    tier = "Continuous7Days"
  }
}
'`  


<hr />
