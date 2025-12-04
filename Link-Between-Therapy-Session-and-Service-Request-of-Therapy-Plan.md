Yes, there is a link between Therapy Plan and Service Request. The `Therapy Plan Detail` child table has a `service_request` field that stores the reference to the Service Request [1](#1-0) .

## Linking Session Status Changes to Service Request

The Therapy Session automatically updates the linked Service Request status through these events:

### 1. When Therapy Session is Created
```python
def after_insert(self):
    if self.service_request:
        update_service_request_status(
            self.service_request, self.doctype, self.name, "completed-Request Status"
        )
``` [2](#1-1) 

### 2. When Therapy Session is Submitted
```python
def on_submit(self):
    # ... other code ...
    if self.service_request:
        frappe.db.set_value("Service Request", self.service_request, "status", "Completed")
``` [3](#1-2) 

### 3. When Therapy Session is Cancelled
```python
def on_cancel(self):
    # ... other code ...
    if self.service_request:
        frappe.db.set_value("Service Request", self.service_request, "status", "active-Request Status")
``` [4](#1-3) 

## Complete Workflow

1. **Service Request Creation**: From Patient Encounter, when therapies are prescribed [5](#1-4) 

2. **Therapy Plan Linking**: The Service Request is linked in the Therapy Plan Detail

3. **Session Creation**: Therapy Sessions can be created from Service Requests [6](#1-5) 

4. **Status Updates**: The session lifecycle events automatically update the Service Request status

The `update_service_request_status` function in `service_request.py` handles the status updates [7](#1-6) .

## Notes

- The Service Request field in Therapy Plan Detail is read-only and populated automatically [1](#1-0) 
- Service Requests prevent duplicate Therapy Session creation [8](#1-7) 
- The UI provides buttons to create Therapy Sessions directly from Service Requests [9](#1-8) 

Wiki pages you might want to explore:
- [System Architecture and Design (Tacten/biograph)](/wiki/Tacten/biograph#1.1)
- [Inpatient Services and Occupancy Management (Tacten/biograph)](/wiki/Tacten/biograph#5.3)

### Citations

**File:** healthcare/healthcare/doctype/therapy_plan_detail/therapy_plan_detail.json (L74-80)
```json
	  "allow_on_submit": 1,
	  "fieldname": "service_request",
	  "fieldtype": "Data",
	  "label": "Service Request",
	  "no_copy": 1,
	  "read_only": 1
	 },
```

**File:** healthcare/healthcare/doctype/therapy_session/therapy_session.py (L49-53)
```python
	def after_insert(self):
		if self.service_request:
			update_service_request_status(
				self.service_request, self.doctype, self.name, "completed-Request Status"
			)
```

**File:** healthcare/healthcare/doctype/therapy_session/therapy_session.py (L68-69)
```python
		if self.service_request:
			frappe.db.set_value("Service Request", self.service_request, "status", "active-Request Status")
```

**File:** healthcare/healthcare/doctype/therapy_session/therapy_session.py (L116-117)
```python
		if self.service_request:
			frappe.db.set_value("Service Request", self.service_request, "status", "Completed")
```

**File:** healthcare/healthcare/doctype/therapy_session/therapy_session.py (L165-177)
```python
		if self.service_request:
			therapy_session = frappe.db.exists(
				"Therapy Session",
				{"service_request": self.service_request, "docstatus": ["!=", 2]},
			)
			if therapy_session:
				frappe.throw(
					_("Therapy Session {0} already created from service request {1}").format(
						frappe.bold(get_link_to_form("Therapy Session", therapy_session)),
						frappe.bold(get_link_to_form("Service Request", self.service_request)),
					),
					title=_("Already Exist"),
				)
```

**File:** healthcare/healthcare/doctype/patient_encounter/patient_encounter.py (L211-218)
```python
		if self.therapies:
			for therapy in self.therapies:
				if not therapy.service_request:
					therapy_type = frappe.get_doc("Therapy Type", therapy.therapy_type)
					order = self.get_order_details(therapy_type, therapy)
					order.insert(ignore_permissions=True, ignore_mandatory=True)
					order.submit()
					therapy.service_request = order.name
```

**File:** healthcare/healthcare/doctype/service_request/service_request.py (L101-103)
```python
def update_service_request_status(service_request, service_dt, service_dn, status=None, qty=1):
	# TODO: fix status updates from linked docs
	set_service_request_status(service_request, status)
```

**File:** healthcare/healthcare/doctype/service_request/service_request.py (L179-207)
```python
def make_therapy_session(service_request):
	if isinstance(service_request, string_types):
		service_request = json.loads(service_request)
		service_request = frappe._dict(service_request)

	if (
		frappe.db.get_single_value("Healthcare Settings", "process_service_request_only_if_paid")
		and service_request.billing_status != "Invoiced"
	):
		frappe.throw(
			_("Service Request need to be invoiced before proceeding"),
			title=_("Payment Required"),
		)

	doc = frappe.new_doc("Therapy Session")
	doc.therapy_type = service_request.template_dn
	doc.service_request = service_request.name
	doc.company = service_request.company
	doc.patient = service_request.patient
	doc.patient_name = service_request.patient_name
	doc.gender = service_request.patient_gender
	doc.patient_age = service_request.patient_age_data
	doc.practitioner = service_request.practitioner
	doc.department = service_request.medical_department
	doc.start_date = service_request.occurrence_date
	doc.start_time = service_request.occurrence_time
	doc.invoiced = service_request.invoiced

	return doc
```

**File:** healthcare/healthcare/doctype/service_request/service_request.js (L77-93)
```javascript
		} else if (frm.doc.template_dt === 'Therapy Type') {
			frm.add_custom_button(__("Therapy Session"), function() {
				frappe.db.get_value("Therapy Session", {"service_request": frm.doc.name, "docstatus":["!=", 2]}, "name")
				.then(r => {
					if (Object.keys(r.message).length == 0) {
						frm.trigger('make_therapy_session');
					} else {
						if (r.message && r.message.name) {
							frappe.set_route("Form", "Therapy Session", r.message.name);
							frappe.show_alert({
								message: __(`Therapy Session is already created`),
								indicator: "info",
							});
						}
					}
				})
			}, __('Create'));
```
