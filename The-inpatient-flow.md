The inpatient flow manages the complete lifecycle of a patient's hospital stay from admission scheduling through discharge. Here's the core workflow:

## Inpatient Status Flow

The `Inpatient Record` DocType tracks patient status through these stages [1](#0-0) :

```mermaid
stateDiagram-v2
    [*] --> Admission Scheduled
    Admission Scheduled --> Admitted
    Admitted --> Discharge Scheduled
    Discharge Scheduled --> Discharged
    Admission Scheduled --> Cancelled
    Discharged --> [*]
    Cancelled --> [*]
```

## Admission Process

### 1. Schedule Admission from Encounter
Admissions are initiated from `Patient Encounter` via the "Schedule Admission" button [2](#0-1) , which opens a dialog collecting admission details [3](#0-2) .

### 2. Create Inpatient Record
The `schedule_inpatient()` function creates the record [4](#0-3) :
- Copies patient demographics from Patient doc
- Transfers encounter data (symptoms, diagnosis, prescriptions) to inpatient record
- Sets initial status to "Admission Scheduled"
- Updates Patient record with inpatient status

### 3. Admit Patient
When patient arrives, the "Admit" button calls `admit_patient()` [5](#0-4) :
- Records admission datetime
- Changes status to "Admitted"
- Creates inpatient occupancy record for service unit
- Updates service unit occupancy status

## Inpatient Stay Management

### Transfer Between Units
The transfer functionality allows moving patients between service units [6](#0-5) :
- Marks previous unit as vacated
- Creates new occupancy record
- Updates service unit statuses accordingly

### Medication Management
Inpatient medications are handled through:
- `Inpatient Medication Order` - Prescriptions from encounter [7](#0-6) 
- `Inpatient Medication Entry` - Actual medication administration

## Discharge Process

### 1. Schedule Discharge
From the admitted record, practitioners can schedule discharge [8](#0-7) .

### 2. Complete Discharge
The `discharge_patient()` function finalizes discharge [9](#0-8) :
- Validates all nursing tasks are complete
- Checks for pending invoices
- Ensures no incomplete service requests
- Records discharge datetime
- Updates patient status to clear inpatient record

## Key Integration Points

- **Patient Encounter**: Triggers admission scheduling and provides clinical context [10](#0-9) 
- **Service Requests**: Linked to inpatient record for billing and tracking [11](#0-10) 
- **Healthcare Service Units**: Track bed/room occupancy throughout stay [12](#0-11) 

## Notes

The inpatient flow is tightly integrated with the clinical workflow through the Patient Encounter system, which serves as the entry point for both outpatient and inpatient care pathways. The system maintains referential integrity by updating related documents (Patient, Service Requests, Service Units) as the inpatient record progresses through its lifecycle.

Wiki pages you might want to explore:
- [Clinical Operations and Documentation (Tacten/biograph)](/wiki/Tacten/biograph#4)

### Citations

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.json (L168-174)
```json
   "default": "Admission Scheduled",
   "fieldname": "status",
   "fieldtype": "Select",
   "in_list_view": 1,
   "label": "Status",
   "options": "Admission Scheduled\nAdmitted\nDischarge Scheduled\nDischarged\nCancelled",
   "read_only": 1
```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.json (L324-328)
```json
   "fieldname": "inpatient_occupancies",
   "fieldtype": "Table",
   "options": "Inpatient Occupancy",
   "permlevel": 2
  },
```

**File:** healthcare/healthcare/doctype/patient_encounter/patient_encounter.js (L7-23)
```javascript
			frm.doc.inpatient_status == 'Admission Scheduled') {
				frappe.db.get_value('Inpatient Record', frm.doc.inpatient_record,
					['admission_encounter', 'status']).then(r => {
						if (r.message) {
							if (r.message.admission_encounter == frm.doc.name &&
								r.message.status == 'Admission Scheduled') {
									frm.add_custom_button(__('Cancel Admission'), function() {
										cancel_ip_order(frm);
									});
								}
							if (r.message.status == 'Admitted') {
								frm.add_custom_button(__('Schedule Discharge'), function() {
									schedule_discharge(frm);
								});
							}
						}
				})
```

**File:** healthcare/healthcare/doctype/patient_encounter/patient_encounter.js (L108-110)
```javascript
					frm.add_custom_button(__('Schedule Admission'), function() {
						schedule_inpatient(frm);
					});
```

**File:** healthcare/healthcare/doctype/patient_encounter/patient_encounter.js (L401-447)
```javascript
	var dialog = new frappe.ui.Dialog({
		title: 'Patient Admission',
		fields: [
			{fieldtype: 'Link', label: 'Medical Department', fieldname: 'medical_department', options: 'Medical Department', reqd: 1},
			{fieldtype: 'Link', label: 'Healthcare Practitioner (Primary)', fieldname: 'primary_practitioner', options: 'Healthcare Practitioner', reqd: 1},
			{fieldtype: 'Link', label: 'Healthcare Practitioner (Secondary)', fieldname: 'secondary_practitioner', options: 'Healthcare Practitioner'},
			{fieldtype: 'Link', label: 'Nursing Checklist Template', fieldname: 'admission_nursing_checklist_template', options: 'Nursing Checklist Template'},
			{fieldtype: 'Column Break'},
			{fieldtype: 'Date', label: 'Admission Ordered For', fieldname: 'admission_ordered_for', default: 'Today'},
			{fieldtype: 'Link', label: 'Service Unit Type', fieldname: 'service_unit_type', options: 'Healthcare Service Unit Type'},
			{fieldtype: 'Int', label: 'Expected Length of Stay', fieldname: 'expected_length_of_stay'},
			{fieldtype: 'Section Break'},
			{fieldtype: 'Long Text', label: 'Admission Instructions', fieldname: 'admission_instruction'}
		],
		primary_action_label: __('Order Admission'),
		primary_action : function() {
			var args = {
				patient: frm.doc.patient,
				admission_encounter: frm.doc.name,
				referring_practitioner: frm.doc.practitioner,
				company: frm.doc.company,
				medical_department: dialog.get_value('medical_department'),
				primary_practitioner: dialog.get_value('primary_practitioner'),
				secondary_practitioner: dialog.get_value('secondary_practitioner'),
				admission_ordered_for: dialog.get_value('admission_ordered_for'),
				admission_service_unit_type: dialog.get_value('service_unit_type'),
				expected_length_of_stay: dialog.get_value('expected_length_of_stay'),
				admission_instruction: dialog.get_value('admission_instruction'),
				admission_nursing_checklist_template: dialog.get_value('admission_nursing_checklist_template')
			}
			frappe.call({
				method: 'healthcare.healthcare.doctype.inpatient_record.inpatient_record.schedule_inpatient',
				args: {
					args: args
				},
				callback: function(data) {
					if (!data.exc) {
						frm.reload_doc();
					}
				},
				freeze: true,
				freeze_message: __('Scheduling Patient Admission')
			});
			frm.refresh_fields();
			dialog.hide();
		}
	});
```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L112-162)
```python
def schedule_inpatient(args):
	admission_order = json.loads(args)  # admission order via Encounter
	if (
		not admission_order
		or not admission_order["patient"]
		or not admission_order["admission_encounter"]
	):
		frappe.throw(_("Missing required details, did not create Inpatient Record"))

	inpatient_record = frappe.new_doc("Inpatient Record")

	# Admission order details
	set_details_from_ip_order(inpatient_record, admission_order)

	# Patient details
	patient = frappe.get_doc("Patient", admission_order["patient"])
	inpatient_record.patient = patient.name
	inpatient_record.patient_name = patient.patient_name
	inpatient_record.gender = patient.sex
	inpatient_record.blood_group = patient.blood_group
	inpatient_record.dob = patient.dob
	inpatient_record.mobile = patient.mobile
	inpatient_record.email = patient.email
	inpatient_record.phone = patient.phone
	inpatient_record.scheduled_date = today()

	# Set encounter details
	encounter = frappe.get_doc("Patient Encounter", admission_order["admission_encounter"])
	if encounter and encounter.symptoms:  # Symptoms
		set_ip_child_records(inpatient_record, "chief_complaint", encounter.symptoms)

	if encounter and encounter.diagnosis:  # Diagnosis
		set_ip_child_records(inpatient_record, "diagnosis", encounter.diagnosis)

	if encounter and encounter.drug_prescription:  # Medication
		set_ip_child_records(inpatient_record, "drug_prescription", encounter.drug_prescription)

	if encounter and encounter.lab_test_prescription:  # Lab Tests
		set_ip_child_records(inpatient_record, "lab_test_prescription", encounter.lab_test_prescription)

	if encounter and encounter.procedure_prescription:  # Procedure Prescription
		set_ip_child_records(
			inpatient_record, "procedure_prescription", encounter.procedure_prescription
		)

	if encounter and encounter.therapies:  # Therapies
		inpatient_record.therapy_plan = encounter.therapy_plan
		set_ip_child_records(inpatient_record, "therapies", encounter.therapies)

	inpatient_record.status = "Admission Scheduled"
	inpatient_record.save(ignore_permissions=True)
```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L276-286)
```python
def discharge_patient(inpatient_record):
	validate_nursing_tasks(inpatient_record)

	validate_inpatient_invoicing(inpatient_record)

	validate_incompleted_service_requests(inpatient_record)

	inpatient_record.discharge_datetime = now_datetime()
	inpatient_record.status = "Discharged"

	inpatient_record.save(ignore_permissions=True)
```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L406-421)
```python
def admit_patient(inpatient_record, service_unit, check_in, expected_discharge=None):
	validate_nursing_tasks(inpatient_record)

	inpatient_record.admitted_datetime = check_in
	inpatient_record.status = "Admitted"
	inpatient_record.expected_discharge = expected_discharge

	inpatient_record.set("inpatient_occupancies", [])
	transfer_patient(inpatient_record, service_unit, check_in)

	frappe.db.set_value(
		"Patient",
		inpatient_record.patient,
		{"inpatient_status": "Admitted", "inpatient_record": inpatient_record.name},
	)

```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L423-430)
```python
def transfer_patient(inpatient_record, service_unit, check_in):
	item_line = inpatient_record.append("inpatient_occupancies", {})
	item_line.service_unit = service_unit
	item_line.check_in = check_in

	inpatient_record.save(ignore_permissions=True)

	frappe.db.set_value("Healthcare Service Unit", service_unit, "occupancy_status", "Occupied")
```

**File:** healthcare/healthcare/doctype/inpatient_medication_entry/inpatient_medication_entry.py (L22-32)
```python
	def get_medication_orders(self):
		# pull inpatient medication orders based on selected filters
		orders = get_pending_medication_orders(self)

		if orders:
			self.add_mo_to_table(orders)
			return self
		else:
			self.set("medication_orders", [])
			frappe.msgprint(_("No pending medication orders found for selected criteria"))

```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.js (L33-35)
```javascript
				frm.add_custom_button(__('Schedule Discharge'), function() {
					schedule_discharge(frm);
				});
```

**File:** healthcare/healthcare/doctype/service_request/service_request.json (L348-361)
```json
   "fetch_from": "patient.inpatient_record",
   "fieldname": "inpatient_record",
   "fieldtype": "Link",
   "label": "Inpatient Record",
   "options": "Inpatient Record",
   "read_only": 1
  },
  {
   "fetch_from": "patient.inpatient_status",
   "fieldname": "inpatient_status",
   "fieldtype": "Data",
   "label": "Inpatient Status",
   "read_only": 1
  },
```
