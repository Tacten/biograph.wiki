

## 1. Patient Inpatient Admission Flow

The inpatient admission process follows a three-stage lifecycle:

### Stage 1: Admission Scheduled
The flow typically starts from a **Patient Encounter** where a practitioner decides to admit a patient. The `schedule_inpatient()` function creates an Inpatient Record with status "Admission Scheduled". [1](#0-0) 

This function captures:
- Patient demographics
- Medical department and practitioners
- Service unit type (bed type) required
- Clinical details from the encounter (symptoms, diagnosis, medications, lab tests, procedures, therapies)
- Admission nursing checklist template (if configured)

When the Inpatient Record is created, it automatically:
- Updates the patient's inpatient status
- Links associated Medication Requests and Service Requests to the inpatient record
- Creates nursing tasks from the admission checklist template [2](#0-1) 

### Stage 2: Admitted
The actual admission is triggered through the `admit_patient()` function, typically via a dialog in the UI. [3](#0-2) 

This process:
- Validates that all mandatory nursing tasks are completed
- Assigns a specific service unit (room/bed)
- Sets the admission datetime
- Changes status to "Admitted"
- Updates the bed's occupancy status to "Occupied"
- Creates an entry in the `inpatient_occupancies` child table

### Stage 3: Discharge
Discharge follows a two-step process:
1. **Schedule Discharge**: The `schedule_discharge()` function marks the discharge as ordered, checks out the patient from their bed, and creates discharge nursing tasks. [4](#0-3) 

2. **Complete Discharge**: The `discharge_patient()` function validates nursing tasks, checks for unbilled services, and validates incomplete service requests before finalizing the discharge. [5](#0-4) 

## 2. ADT (Admission, Discharge, Transfer) Flow

### Transfer Between Beds/Units
The system supports patient transfers between service units while maintaining occupancy history. The `transfer_patient()` function adds a new occupancy entry and updates the new bed's status to "Occupied". [6](#0-5) 

The `patient_leave_service_unit()` function marks the previous bed as vacant and records the checkout time. [7](#0-6) 

All occupancy changes are tracked in the `inpatient_occupancies` child table with check-in/check-out timestamps.

## 3. Medication Management and Administration

The medication workflow involves multiple stages:

### Creating Medication Orders
**Inpatient Medication Order** documents are created from Patient Encounters. The `get_from_encounter()` method pulls drug prescriptions and the `add_order_entries()` method expands them into individual doses based on dosage schedules. [8](#0-7) 

Each order entry includes:
- Drug code and name
- Dosage and form
- Specific date and time for administration

The system tracks completion status: Draft → Submitted → Pending → In Process → Completed. [9](#0-8) 

### Medication Administration
**Inpatient Medication Entry** documents are used to record actual medication administration. The `get_medication_orders()` method pulls pending orders based on filters (date range, time range, patient, practitioner, service unit). [10](#0-9) 

Upon submission:
- Stock is consumed if configured (via Stock Entry)
- Medication orders are marked as completed
- The completion count on parent orders is updated [11](#0-10) 

The system validates stock availability before processing and prevents administration of cancelled orders. [12](#0-11) 

### Medication Requests
For broader order management, the **Medication Request** doctype extends the service request controller and handles billing integration, repeat prescriptions, and dispensing tracking. [13](#0-12) 

## 4. Nursing Tasks Workflow

Nursing tasks provide a checklist-based workflow for clinical activities:

### Task Creation
Tasks are created from **Nursing Checklist Templates** which define activities, durations, time offsets, and whether they're mandatory. The `create_nursing_tasks_from_template()` class method automatically generates tasks. [14](#0-13) 

Tasks can be linked to various reference documents:
- Inpatient Records (admission/discharge checklists)
- Clinical Procedures (pre-op/post-op)
- Lab Tests
- Therapy Sessions

### Task Lifecycle
Tasks follow this status flow: Draft → Requested → In Progress → Completed

- **Requested**: Task is submitted and awaiting action
- **In Progress**: Sets `task_start_time` automatically
- **Completed**: Records `task_end_time` and calculates duration. Must link to a task document (e.g., Vital Signs) [15](#0-14) 

### Validation Integration
The system can validate that mandatory nursing tasks are completed before allowing critical actions. The `validate_nursing_tasks()` utility function checks this. For example, admission and discharge operations validate their respective checklists. [16](#0-15) 

## 5. Bed Allocation and Management

### Healthcare Service Units
**Healthcare Service Units** represent the physical structure of the facility using a nested set (tree structure). They can be:
- Groups (departments, wards)
- Individual units (beds, consultation rooms, operation theaters) [17](#0-16) 

### Service Unit Properties
Properties are inherited from **Healthcare Service Unit Types**:
- `inpatient_occupancy`: Whether the unit can be occupied by inpatients
- `allow_appointments`: Whether it can be used for appointments
- `is_billable`: Whether occupancy is billed
- `occupancy_status`: Vacant/Occupied (for inpatient units) [18](#0-17) 

### Bed Allocation
When admitting or transferring patients, the UI filters available service units to show only:
- Non-group units (actual beds, not departments)
- Units with `inpatient_occupancy = 1`
- Units with `occupancy_status = 'Vacant'` [19](#0-18) 

### Occupancy Tracking
The **Inpatient Occupancy** child table maintains the complete history of a patient's bed assignments with:
- Service unit
- Check-in and check-out timestamps
- Whether the patient has left
- Invoice status

This enables accurate billing and occupancy reporting. [20](#0-19) 

### Bulk Creation
The system supports creating multiple service units at once (e.g., creating 50 beds in a ward) through the `add_multiple_service_units()` function. [21](#0-20) 

## Notes

The system is built on Frappe/ERPNext and follows HL7 FHIR design principles. All workflows integrate with:
- **Billing**: Tracks invoiced status for occupancies and services
- **Inventory**: Medication administration can consume stock automatically
- **Roles & Permissions**: Built-in Frappe security model
- **Service Requests**: Lab tests, procedures, and therapies are managed as orders
- **Patient Medical Records**: All encounters and activities are recorded in patient history

The validation system prevents common errors like double-admission, discharge with pending orders, or task completion without proper documentation.

### Citations

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L19-52)
```python
	def after_insert(self):
		frappe.db.set_value("Patient", self.patient, "inpatient_record", self.name)
		frappe.db.set_value("Patient", self.patient, "inpatient_status", self.status)

		if self.admission_encounter:  # Update encounter
			frappe.db.set_value(
				"Patient Encounter",
				self.admission_encounter,
				{"inpatient_record": self.name, "inpatient_status": self.status},
			)

			filters = {"order_group": self.admission_encounter, "docstatus": 1}
			medication_requests = frappe.get_all("Medication Request", filters, ["name"])
			service_requests = frappe.get_all("Service Request", filters, ["name"])

			for service_request in service_requests:
				frappe.db.set_value(
					"Service Request",
					service_request.name,
					{"inpatient_record": self.name, "inpatient_status": self.status},
				)

			for medication_request in medication_requests:
				frappe.db.set_value(
					"Medication Request",
					medication_request.name,
					{"inpatient_record": self.name, "inpatient_status": self.status},
				)

		if self.admission_nursing_checklist_template:
			NursingTask.create_nursing_tasks_from_template(
				template=self.admission_nursing_checklist_template,
				doc=self,
			)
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

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L220-250)
```python
def schedule_discharge(args):
	discharge_order = json.loads(args)
	inpatient_record_id = frappe.db.get_value(
		"Patient", discharge_order["patient"], "inpatient_record"
	)

	if inpatient_record_id:

		inpatient_record = frappe.get_doc("Inpatient Record", inpatient_record_id)
		check_out_inpatient(inpatient_record)
		set_details_from_ip_order(inpatient_record, discharge_order)
		inpatient_record.status = "Discharge Scheduled"
		inpatient_record.save(ignore_permissions=True)

		frappe.db.set_value(
			"Patient", discharge_order["patient"], "inpatient_status", inpatient_record.status
		)
		if inpatient_record.discharge_encounter:
			frappe.db.set_value(
				"Patient Encounter",
				inpatient_record.discharge_encounter,
				"inpatient_status",
				inpatient_record.status,
			)

		if inpatient_record.discharge_nursing_checklist_template:
			NursingTask.create_nursing_tasks_from_template(
				inpatient_record.discharge_nursing_checklist_template,
				inpatient_record,
				start_time=now_datetime(),
			)
```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L265-273)
```python
def check_out_inpatient(inpatient_record):
	if inpatient_record.inpatient_occupancies:
		for inpatient_occupancy in inpatient_record.inpatient_occupancies:
			if inpatient_occupancy.left != 1:
				inpatient_occupancy.left = True
				inpatient_occupancy.check_out = now_datetime()
				frappe.db.set_value(
					"Healthcare Service Unit", inpatient_occupancy.service_unit, "occupancy_status", "Vacant"
				)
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

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L423-431)
```python
def transfer_patient(inpatient_record, service_unit, check_in):
	item_line = inpatient_record.append("inpatient_occupancies", {})
	item_line.service_unit = service_unit
	item_line.check_in = check_in

	inpatient_record.save(ignore_permissions=True)

	frappe.db.set_value("Healthcare Service Unit", service_unit, "occupancy_status", "Occupied")

```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.py (L433-442)
```python
def patient_leave_service_unit(inpatient_record, check_out, leave_from):
	if inpatient_record.inpatient_occupancies:
		for inpatient_occupancy in inpatient_record.inpatient_occupancies:
			if inpatient_occupancy.left != 1 and inpatient_occupancy.service_unit == leave_from:
				inpatient_occupancy.left = True
				inpatient_occupancy.check_out = check_out
				frappe.db.set_value(
					"Healthcare Service Unit", inpatient_occupancy.service_unit, "occupancy_status", "Vacant"
				)
	inpatient_record.save(ignore_permissions=True)
```

**File:** healthcare/healthcare/doctype/inpatient_medication_order/inpatient_medication_order.py (L54-65)
```python
	def set_status(self):
		status = {"0": "Draft", "1": "Submitted", "2": "Cancelled"}[cstr(self.docstatus or 0)]

		if self.docstatus == 1:
			if not self.completed_orders:
				status = "Pending"
			elif self.completed_orders < self.total_orders:
				status = "In Process"
			else:
				status = "Completed"

		self.db_set("status", status)
```

**File:** healthcare/healthcare/doctype/inpatient_medication_order/inpatient_medication_order.py (L84-90)
```python
	@frappe.whitelist()
	def get_from_encounter(self, encounter):
		patient_encounter = frappe.get_doc("Patient Encounter", encounter)
		if not patient_encounter.drug_prescription:
			return
		for drug in patient_encounter.drug_prescription:
			self.add_order_entries(drug)
```

**File:** healthcare/healthcare/doctype/inpatient_medication_entry/inpatient_medication_entry.py (L22-31)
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

**File:** healthcare/healthcare/doctype/inpatient_medication_entry/inpatient_medication_entry.py (L54-65)
```python
	def on_submit(self):
		self.validate_medication_orders()
		success_msg = ""
		if self.update_stock:
			stock_entry = self.process_stock()
			success_msg += _("Stock Entry {0} created and ").format(
				frappe.bold(get_link_to_form("Stock Entry", stock_entry))
			)

		self.update_medication_orders()
		success_msg += _("Inpatient Medication Orders updated successfully")
		frappe.msgprint(success_msg, title=_("Success"), indicator="green")
```

**File:** healthcare/healthcare/doctype/inpatient_medication_entry/inpatient_medication_entry.py (L142-176)
```python
	def check_stock_qty(self):
		drug_shortage = get_drug_shortage_map(self.medication_orders, self.warehouse)

		if drug_shortage:
			message = _("Quantity not available for the following items in warehouse {0}. ").format(
				frappe.bold(self.warehouse)
			)
			message += _(
				"Please enable Allow Negative Stock in Stock Settings or create Stock Entry to proceed."
			)

			formatted_item_rows = ""

			for drug, shortage_qty in drug_shortage.items():
				item_link = get_link_to_form("Item", drug)
				formatted_item_rows += """
					<td>{0}</td>
					<td>{1}</td>
				</tr>""".format(
					item_link, frappe.bold(shortage_qty)
				)

			message += """
				<table class='table'>
					<thead>
						<th>{0}</th>
						<th>{1}</th>
					</thead>
					{2}
				</table>
			""".format(
				_("Drug Code"), _("Shortage Qty"), formatted_item_rows
			)

			frappe.throw(message, title=_("Insufficient Stock"), is_minimizable=True, wide=True)
```

**File:** healthcare/healthcare/doctype/medication_request/medication_request.py (L12-50)
```python
class MedicationRequest(ServiceRequestController):
	def on_update_after_submit(self):
		self.validate_invoiced_qty()

	def set_title(self):
		if frappe.flags.in_import and self.title:
			return
		self.title = f"{self.patient_name} - {self.medication or self.medication_item}"

	def before_insert(self):
		self.calculate_total_dispensable_quantity()

		if self.amended_from:
			frappe.db.set_value(
				"Medication Request", self.amended_from, "status", "stopped-Medication Request Status"
			)

	def set_order_details(self):
		if self.medication:
			medication = frappe.get_doc("Medication", self.medication)
			# set item code
			self.item_code = medication.get("item")

			if not self.staff_role and medication.get("staff_role"):
				self.staff_role = medication.staff_role

		if not self.intent:
			self.intent = frappe.db.get_single_value("Healthcare Settings", "default_intent")

		if not self.priority:
			self.priority = frappe.db.get_single_value("Healthcare Settings", "default_priority")

	def calculate_total_dispensable_quantity(self):
		if self.number_of_repeats_allowed:
			self.total_dispensable_quantity = self.quantity + (
				self.number_of_repeats_allowed * self.quantity
			)
		else:
			self.total_dispensable_quantity = self.quantity
```

**File:** healthcare/healthcare/doctype/nursing_task/nursing_task.py (L34-54)
```python
	def on_update_after_submit(self):
		if self.status == "Completed" and self.task_doctype and not self.task_document_name:
			frappe.throw(_("Not Allowed to 'Complete' Nursing Task without linking Task Document"))

		if self.status == "Draft":
			frappe.throw(_("Nursing Task cannot be 'Draft' after submission"))

		if self.status == "In Progress":
			if not self.task_start_time:
				self.db_set("task_start_time", now_datetime())

		elif self.status == "Completed":
			task_end_time = now_datetime()
			self.db_set(
				{
					"task_end_time": task_end_time,
					"task_duration": time_diff_in_seconds(task_end_time, self.task_start_time),
				}
			)

		self.notify_update()
```

**File:** healthcare/healthcare/doctype/nursing_task/nursing_task.py (L70-79)
```python
	@classmethod
	def create_nursing_tasks_from_template(cls, template, doc, start_time=None, post_event=True):
		tasks = frappe.get_all(
			"Nursing Checklist Template Task",
			filters={"parent": template},
			fields=["*"],
		)

		start_time = start_time or now_datetime()
		NursingTask.create_nursing_tasks(tasks, doc, start_time, post_event)
```

**File:** healthcare/healthcare/doctype/healthcare_service_unit/healthcare_service_unit.py (L15-24)
```python
class HealthcareServiceUnit(NestedSet):
	nsm_parent_field = "parent_healthcare_service_unit"

	def onload(self):
		"""Load address and contacts in `__onload`"""
		load_address_and_contact(self)

	def validate(self):
		self.set_service_unit_properties()

```

**File:** healthcare/healthcare/doctype/healthcare_service_unit/healthcare_service_unit.py (L43-63)
```python
	def set_service_unit_properties(self):
		if cint(self.is_group):
			self.allow_appointments = False
			self.overlap_appointments = False
			self.inpatient_occupancy = False
			self.service_unit_capacity = 0
			self.occupancy_status = ""
			self.service_unit_type = ""
		elif self.service_unit_type != "":
			service_unit_type = frappe.get_doc("Healthcare Service Unit Type", self.service_unit_type)
			self.allow_appointments = service_unit_type.allow_appointments
			self.inpatient_occupancy = service_unit_type.inpatient_occupancy

			if self.inpatient_occupancy and self.occupancy_status != "":
				self.occupancy_status = "Vacant"

			if service_unit_type.overlap_appointments:
				self.overlap_appointments = True
			else:
				self.overlap_appointments = False
				self.service_unit_capacity = 0
```

**File:** healthcare/healthcare/doctype/healthcare_service_unit/healthcare_service_unit.py (L73-141)
```python
@frappe.whitelist()
def add_multiple_service_units(parent, data):
	"""
	parent - parent service unit under which the service units are to be created
	data (dict) - company, healthcare_service_unit_name, count, service_unit_type, warehouse, service_unit_capacity
	"""
	if not parent or not data:
		return

	data = json.loads(data)
	company = (
		data.get("company")
		or frappe.defaults.get_defaults().get("company")
		or frappe.db.get_single_value("Global Defaults", "default_company")
	)

	if not data.get("healthcare_service_unit_name") or not company:
		frappe.throw(
			_("Service Unit Name and Company are mandatory to create Healthcare Service Units"),
			title=_("Missing Required Fields"),
		)

	count = cint(data.get("count") or 0)
	if count <= 0:
		frappe.throw(
			_("Number of Service Units to be created should at least be 1"),
			title=_("Invalid Number of Service Units"),
		)

	capacity = cint(data.get("service_unit_capacity") or 1)

	service_unit = {
		"doctype": "Healthcare Service Unit",
		"parent_healthcare_service_unit": parent if parent != company else None,
		"service_unit_type": data.get("service_unit_type") or None,
		"service_unit_capacity": capacity if capacity > 0 else 1,
		"warehouse": data.get("warehouse") or None,
		"company": company,
	}

	service_unit_name = "{}".format(data.get("healthcare_service_unit_name").strip(" -"))

	last_suffix = frappe.db.sql(
		"""SELECT
		IFNULL(MAX(CAST(SUBSTRING(name FROM %(start)s FOR 4) AS UNSIGNED)), 0)
		FROM `tabHealthcare Service Unit`
		WHERE name like %(prefix)s AND company=%(company)s""",
		{
			"start": len(service_unit_name) + 2,
			"prefix": "{}-%".format(service_unit_name),
			"company": company,
		},
		as_list=1,
	)[0][0]
	start_suffix = cint(last_suffix) + 1

	failed_list = []
	for i in range(start_suffix, count + start_suffix):
		# name to be in the form WARD-####
		service_unit["healthcare_service_unit_name"] = "{}-{}".format(
			service_unit_name, cstr("%0*d" % (4, i))
		)
		service_unit_doc = frappe.get_doc(service_unit)
		try:
			service_unit_doc.insert()
		except Exception:
			failed_list.append(service_unit["healthcare_service_unit_name"])

	return failed_list
```

**File:** healthcare/healthcare/doctype/inpatient_record/inpatient_record.js (L135-144)
```javascript
	dialog.fields_dict['service_unit'].get_query = function() {
		return {
			filters: {
				'is_group': 0,
				'company': frm.doc.company,
				'service_unit_type': dialog.get_value('service_unit_type'),
				'occupancy_status' : 'Vacant'
			}
		};
	};
```
