# Terraform State Path
Fix backend state file path to follow stage-N-slug.tfstate convention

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
<tr><td><a href="#TFM-TF-003">TFM-TF-003</a></td><td>Replace terraform.tfstate with the correct stage-N-slug.tfstate path</td></tr>
</tbody>
</table>

<hr />

## TFM-TF-003
Replace terraform.tfstate with the correct stage-N-slug.tfstate path

**Rationale:** Downstream stages reference upstream state via terraform_remote_state with paths following the stage-N-slug.tfstate convention. Using the default terraform.tfstate breaks all cross-stage references silently.  
**Agents:** `terraform-agent`

### Targets

*All*

**Type:** Structured  
**Search:** `'terraform.tfstate or empty backend local'`  
**Replace:** `'stage-N-slug.tfstate'`  
**Handler:** `fix_state_path`

<hr />
