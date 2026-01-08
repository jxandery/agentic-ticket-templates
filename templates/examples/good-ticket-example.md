# Example: Well-Structured Agentic Ticket

## CM-10579: Add phone number source tracking to patient updates

## Summary
Track the source of phone number changes (patient portal, care team, import) for audit and debugging purposes.

## Context
### Current State
- **Location**: `app/models/patient.rb`, `app/controllers/api/v1/patients_controller.rb`
- **Current Behavior**: Phone numbers are updated without recording the source of the change
- **Problem Statement**: Unable to debug incorrect phone numbers or identify patterns in data quality issues

### Technical Environment
- **Services Involved**: Patient Service, Audit Service
- **Database Tables**: `patients`, `audit_logs`
- **API Endpoints**: `PUT /api/v1/patients/:id`
- **Dependencies**: None - using existing Rails audit patterns

## Requirements

### Functional Requirements
1. [ ] Add `phone_number_source` column to patients table (enum type)
2. [ ] Record source when phone number changes via API
3. [ ] Record source when phone number changes via admin panel
4. [ ] Include source in audit log entries
5. [ ] Backfill existing records with source "legacy"

### Non-Functional Requirements
- **Performance**: Migration must complete in < 5 minutes on production data (2M records)
- **Security**: Source information should not be exposed in patient-facing APIs
- **Backward Compatibility**: Existing API calls without source should default to "unknown"

## Implementation Constraints

### Must Follow
- [ ] Use Rails enum for phone_number_source (see `app/models/appointment.rb:23` for pattern)
- [ ] Follow audit logging pattern from `app/models/concerns/auditable.rb`
- [ ] Maintain existing phone number validation rules

### Must NOT Do
- [ ] Do not modify phone number format or validation
- [ ] Do not break existing integrations (assume source is optional)
- [ ] Do not expose source field in patient portal API

## Acceptance Criteria

### Test Coverage Required
```ruby
# spec/models/patient_spec.rb
describe "phone number source tracking" do
  it "records source when updated via API" do
    patient = create(:patient)
    patient.update(phone_number: "555-1234", phone_number_source: "patient_portal")
    expect(patient.phone_number_source).to eq("patient_portal")
  end

  it "defaults to 'unknown' when source not provided" do
    patient = create(:patient)
    patient.update(phone_number: "555-1234")
    expect(patient.phone_number_source).to eq("unknown")
  end

  it "includes source in audit log" do
    patient = create(:patient)
    patient.update(phone_number: "555-1234", phone_number_source: "care_team")
    audit = patient.audit_logs.last
    expect(audit.changes["phone_number_source"]).to eq(["unknown", "care_team"])
  end
end
```

### Verification Steps
1. [ ] All existing patient_spec.rb tests pass
2. [ ] New tests cover all source types
3. [ ] Migration runs successfully on test database
4. [ ] Audit logs show source changes
5. [ ] API accepts both with and without source parameter

## Examples

### Input/Output Examples
```json
// API Request - With Source
PUT /api/v1/patients/123
{
  "phone_number": "555-123-4567",
  "phone_number_source": "patient_portal"
}

// API Request - Without Source (backward compatible)
PUT /api/v1/patients/123
{
  "phone_number": "555-123-4567"
}

// Response (source not exposed)
{
  "id": 123,
  "phone_number": "555-123-4567",
  "updated_at": "2025-01-08T10:00:00Z"
}

// Audit Log Entry
{
  "action": "update",
  "changes": {
    "phone_number": ["555-000-0000", "555-123-4567"],
    "phone_number_source": ["unknown", "patient_portal"]
  }
}
```

### Error Handling
| Scenario                    | Expected Response                  | HTTP Status |
| --------------------------- | ---------------------------------- | ----------- |
| Invalid source value        | {"error": "Invalid source"}       | 422         |
| Invalid phone format        | {"error": "Invalid phone number"} | 422         |
| Patient not found          | {"error": "Patient not found"}    | 404         |

## Code Location Guidance

### Where to Make Changes
- **Migration**: `db/migrate/[timestamp]_add_phone_number_source_to_patients.rb`
- **Model**: `app/models/patient.rb` (add enum around line 45 with other enums)
- **Controller**: `app/controllers/api/v1/patients_controller.rb:update` (line 67)
- **Admin Controller**: `app/controllers/admin/patients_controller.rb:update`
- **Tests**: `spec/models/patient_spec.rb`, `spec/controllers/api/v1/patients_controller_spec.rb`

### Reference Implementations
- Enum pattern: `app/models/appointment.rb:23-27`
- Audit pattern: `app/models/medication.rb:89-95`
- Migration with backfill: `db/migrate/20240615_add_status_to_appointments.rb`

## Definition of Done
- [ ] Migration created and tested
- [ ] Model updated with enum and validation
- [ ] Controllers accept and store source
- [ ] All tests passing (existing + new)
- [ ] Audit logs include source information
- [ ] Backfill task created for existing records
- [ ] No performance degradation in API response times

## Notes for Agentic Execution
- Run migration in test environment first
- Test with both new and legacy API clients
- Verify audit logs are created correctly
- Use database transaction for backfill to allow rollback
- Add database index on phone_number_source if filtering needed