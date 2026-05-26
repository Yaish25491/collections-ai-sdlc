# microsoft.ad Collection — Coding Standards

Coding conventions for the `ansible-collections/microsoft.ad` Ansible collection.
These guidelines are derived from review feedback and
established patterns across merged PRs.

---

## Module Architecture

### AD-Object Modules (preferred for AD objects)

If the module manages an Active Directory object that has corresponding
`*-AD<Noun>` cmdlets (e.g. `Get-ADReplicationSite`, `Set-ADOrganizationalUnit`),
use the shared `Invoke-AnsibleADObject` framework from `_ADObject` module_utils.

Declare a `PropertyInfo` table and hand off to the framework — it handles spec
creation, get/create/set/remove, diff, check mode, and `ExitJson` automatically.

```powershell
#!powershell
#AnsibleRequires -CSharpUtil Ansible.Basic
#AnsibleRequires -PowerShell ..module_utils._ADObject

$setParams = @{
    PropertyInfo = @(
        [PSCustomObject]@{
            Name      = 'description'
            Option    = @{ type = 'str' }
            Attribute = 'Description'
        }
        [PSCustomObject]@{
            Name      = 'managed_by'
            Option    = @{ type = 'str' }
            Attribute = 'ManagedBy'
            DNLookup  = $true
        }
    )
    ModuleNoun = 'ADReplicationSite'
}
Invoke-AnsibleADObject @setParams
```

Benefits:
- Comparison logic is shared; no need to reimplement checks per property
- Server/credential targeting is automatic
- Diff mode is automatically implemented
- Check mode is handled

Reference examples: `ou.ps1` (simplest), `group.ps1`, `computer.ps1` (complex
with custom `Set`/`Get` blocks).

### Standalone Modules

For modules that do NOT wrap AD object cmdlets (e.g. ADFS, ADCS, KDS), build
the `$spec` manually and call `[Ansible.Basic.AnsibleModule]::Create($args, $spec)`.

Reference examples: `fs_trust.ps1`, `cs_authority.ps1`, `cs_template.ps1`,
`kds_root_key.ps1`.

---

## Human-Friendly Enums and Flags

Always define hashtable mappings for bitwise flags and enum values so that users
can specify **named strings** (self-documenting) or **raw integers** (escape hatch).

```powershell
using namespace System.Management.Automation

$enrollmentFlags = @{
    include_symmetric_algorithms = 0x00000001
    pend_all_requests            = 0x00000002
    publish_to_kra_container     = 0x00000004
}

# Generic conversion — reuse for all flag params
function ConvertTo-FlagValue {
    param(
        [string[]]$InputValues,
        [hashtable]$FlagMap,
        [string]$ParamName
    )
    $result = 0
    foreach ($flag in $InputValues) {
        $flagInt = 0
        if ($FlagMap.ContainsKey($flag)) {
            $result = $result -bor $FlagMap[$flag]
        }
        elseif ([LanguagePrimitives]::TryConvertTo($flag, [int], [ref]$flagInt)) {
            $result = $result -bor $flagInt
        }
        else {
            $validFlags = $FlagMap.Keys -join ", "
            $module.FailJson("Invalid ${ParamName} value '$flag', must be one of: $validFlags, or an integer")
        }
    }
    return $result
}
```

This allows all of the following user inputs:

```yaml
enrollment_flag: 256
enrollment_flag: [flag1, flag2]
enrollment_flag:
  - flag1
  - 0x00800000
```

For enum values (single selection, not bitwise), use a simple hashtable lookup
with the same pattern (named string or int fallback).

---

## Return Values

- Only return values the user **cannot easily derive** (IDs, distinguished names,
  computed properties).
- **Never** return a value that mirrors a required input parameter (e.g. don't
  return `name` if it's required input).
- **Never** return always-constant placeholders (e.g. `reboot_required: false`
  when it's always false). Use `RETURN: {}` if there are no meaningful return
  values.

---

## Diff Mode

- `$Module.Diff.before` = current state of the resource
- `$Module.Diff.after` = desired state after the module runs

If a property is **immutable** (cannot be changed after creation), set
`Diff.after` to the current value, not the desired value, since no change will
occur.

---

## Changelog Fragments

- **New modules**: Do NOT add a changelog fragment. The changelog generator
  automatically adds entries for new modules.
- **Behavior changes to existing modules**: Add a fragment under
  `changelogs/fragments/` with concise past-tense description.

---

## Module Documentation (.yml)

- Use **single quotes** for YAML strings containing backslashes to avoid
  double-escaping:
  ```yaml
  # Good
  - uri: 'C:\Windows\System32\CertSrv\CertEnroll\<CAName>.crl'
  # Bad
  - uri: "C:\\Windows\\System32\\CertSrv\\CertEnroll\\<CAName>.crl"
  ```
- Keep `short_description` concise and accurate.
- Do not repeat information from option descriptions in the module-level
  `description` block.
- Every option needs `description`, `type`, and either `required` or `default`.
- Use `RETURN: {}` when no return values are meaningful.

---

## PowerShell Style

- Do not cast already-typed literals: `0 = 'IP'` not `[int]0 = 'IP'`.
- Define hashtables close to where they are used if they serve a single purpose.
  Don't declare script-level variables for things only used in one block.
- Use `using namespace System.Management.Automation` at the top of the script
  (after copyright, before code) to enable shorthand like `[LanguagePrimitives]`.
- Use `$ErrorActionPreference = 'Stop'` or `-ErrorAction Stop` on cmdlets.

---

## Integration Tests

### Structure

Every module needs a test target at `tests/integration/targets/<module_name>/`:
- `aliases` — contains `windows` and `shippable/windows/groupN`
- `meta/main.yml` — declare dependencies on setup targets
- `tasks/main.yml` — test entry point

### The 4-Stage Test Loop

1. **Create** (check mode + actual): Verify `changed: true`
2. **Idempotency**: Run the same task again, verify `changed: false`
3. **Update**: Modify properties, verify `changed: true`, then idempotency
4. **Remove** (check mode + actual): Verify `changed: true`, then idempotency

### Patterns

- Always use `block: / always:` for cleanup
- Extract shared infrastructure (domain setup, ADCS install, ADFS config) into
  reusable `setup_*` targets referenced via `meta/main.yml` dependencies
- Use `register:` + `assert:` for every state transition
- Test diff mode assertions where applicable

```yaml
- block:
    - name: Create site - check mode
      microsoft.ad.site:
        name: TestSite
        state: present
      check_mode: true
      register: create_check

    - name: Assert check mode reports change
      assert:
        that:
          - create_check is changed

    - name: Create site
      microsoft.ad.site:
        name: TestSite
        state: present
      register: create_result

    - name: Assert created
      assert:
        that:
          - create_result is changed

    - name: Create site again (idempotency)
      microsoft.ad.site:
        name: TestSite
        state: present
      register: create_again

    - name: Assert no change
      assert:
        that:
          - create_again is not changed

  always:
    - name: Remove test site
      microsoft.ad.site:
        name: TestSite
        state: absent
```
