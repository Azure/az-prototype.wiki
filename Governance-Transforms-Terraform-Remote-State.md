# Terraform Remote State
Remove unused terraform_remote_state blocks and their associated variables

**Domain:** `iac`

<hr />

### Checks (1)

<table>
<thead>
<tr>
<th width="185">Check</th><th>Description</th>
</tr>
</thead>
<tbody>
<tr><td><a href="#TFM-TF-001">TFM-TF-001</a></td><td>Remove terraform_remote_state data sources that are declared but never referenced elsewhere in the generated code</td></tr>
</tbody>
</table>

<hr />

## TFM-TF-001
Remove terraform_remote_state data sources that are declared but never referenced elsewhere in the generated code

**Rationale:** Unused remote state blocks add unnecessary upstream dependencies, clutter deploy.sh preflight checks, and confuse QA review. If a data source name does not appear outside its own block, it serves no purpose.  
**Agents:** `terraform-agent`

### Targets

*All*

**Type:** Structured  
**Search:** `'unused terraform_remote_state'`  
**Replace:** `'removed'`  
**Handler:** `remove_unused_remote_state`

<hr />
