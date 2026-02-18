The Insurance Module encompasses several key DocTypes including `Patient Insurance Coverage`, `Insurance Claim`, `Insurance Payor`, `Insurance Payor Contract`, and related entities.



## Insurance Module Overview

The Insurance Module in Biograph manages the complete insurance workflow from patient policy setup through claim submission and payment. The module is accessible via a dedicated Insurance workspace [0-cite-0](#0-cite-0) .



## Key Components

### 1. Insurance Payor
The insurance company or organization that provides coverage. [0-cite-1](#0-cite-1) 

### 2. Insurance Payor Contract
Defines the contractual relationship between your healthcare facility and the insurance payor, including start/end dates, default price lists, and active status. [0-cite-2](#0-cite-2) 

### 3. Patient Insurance Policy
Links a patient to their insurance payor and policy details. [0-cite-3](#0-cite-3) 

### 4. Patient Insurance Coverage
Represents pre-authorization or coverage approval for specific healthcare services. This is the core document that determines what portion of a service will be covered by insurance. [0-cite-4](#0-cite-4) 

### 5. Insurance Claim
Aggregates multiple coverages for submission to the insurance payor for payment. [0-cite-5](#0-cite-5) 



## End-to-End Workflow

### Step 1: Setup Insurance Payor and Contract
Before processing any insurance, you must have an active contract with the insurance payor. [0-cite-6](#0-cite-6) 

### Step 2: Create Patient Insurance Policy
Link the patient to their insurance policy, which includes the policy number, expiry date, and insurance plan. [0-cite-7](#0-cite-7) 

### Step 3: Create Insurance Coverage
When a billable healthcare service is provided, a Patient Insurance Coverage record is created. The system validates the insurance policy and determines coverage based on Item Insurance Eligibility rules. [0-cite-8](#0-cite-8) 

The coverage can be approved automatically or manually depending on the mode of approval. [0-cite-9](#0-cite-9) 

Coverage details are calculated including discount amount, coverage percentage, coverage amount, and patient payable amount. [0-cite-10](#0-cite-10) 

### Step 4: Invoice the Service
When creating a Sales Invoice for the patient, insurance coverage details are automatically populated in the invoice items. [0-cite-11](#0-cite-11) 

The invoice tracks the insurance coverage amount, approved rate, approved quantity, and links back to the Patient Insurance Coverage record. 

### Step 5: Create Insurance Claim
After invoicing, you can create an Insurance Claim to submit to the payor. The claim fetches all eligible coverages based on filters like date range, patient, and insurance policy. [0-cite-12](#0-cite-12) 

The system retrieves coverages that are "Partly Invoiced" or "Invoiced" and have outstanding amounts to be paid by the insurance payor. [0-cite-13](#0-cite-13) 

### Step 6: Update Claim Status
Once submitted to the payor, you can update the status of individual coverages within the claim to "Approved", "Error", or "Rejected" based on payor response. [0-cite-14](#0-cite-14) 

### Step 7: Receive Payment
For approved claims with outstanding amounts, you can create a Payment Entry directly from the Insurance Claim. [0-cite-15](#0-cite-15) 



## Dashboard and Monitoring

The Insurance workspace provides several monitoring tools:
- **Outstanding Claims** and **Outstanding Claims Value** number cards
- **Paid Claims** and **Paid Claims Value** number cards  
- **Insurance Claim Status** chart [0-cite-16](#0-cite-16) 

Quick access shortcuts are available for Eligibility Plans, Insurance Claims, Coverage records, and Sales Invoices with insurance. [0-cite-17](#0-cite-17) 



## Notes

The Insurance Module requires proper setup of Item Insurance Eligibility rules to determine coverage percentages and approval modes for different services. The module integrates tightly with ERPNext's Sales Invoice and Payment Entry systems through custom fields. All insurance-related DocTypes are restricted to the Healthcare domain and require appropriate role permissions (Healthcare Administrator, Accounts User, etc.). [0-cite-18](#0-cite-18) 


### Citations

**File:** healthcare/healthcare/workspace/insurance/insurance.json (L1-20)
```json
{
 "app": "healthcare",
 "charts": [
  {
   "chart_name": "Insurance Claim Status",
   "label": "Insurance Claim Status"
  }
 ],
 "content": "[{\"id\":\"xD5yV5M01A\",\"type\":\"chart\",\"data\":{\"chart_name\":\"Insurance Claim Status\",\"col\":12}},{\"id\":\"QPKJARhNlP\",\"type\":\"spacer\",\"data\":{\"col\":12}},{\"id\":\"7R5geM0eiC\",\"type\":\"number_card\",\"data\":{\"number_card_name\":\"Outstanding Claims\",\"col\":3}},{\"id\":\"7tV1Skv4y5\",\"type\":\"number_card\",\"data\":{\"number_card_name\":\"Outstanding Claims Value\",\"col\":3}},{\"id\":\"wJURP86-v3\",\"type\":\"number_card\",\"data\":{\"number_card_name\":\"Paid Claims\",\"col\":3}},{\"id\":\"-b4MdATviZ\",\"type\":\"number_card\",\"data\":{\"number_card_name\":\"Paid Claims Value\",\"col\":3}},{\"id\":\"4cQDF7WK7s\",\"type\":\"header\",\"data\":{\"text\":\"<span class=\\\"h4\\\">Your Shortcuts</span>\",\"col\":12}},{\"id\":\"X5YMfgIhuK\",\"type\":\"s ... (truncated)
 "creation": "2025-05-30 17:40:59.886349",
 "custom_blocks": [],
 "docstatus": 0,
 "doctype": "Workspace",
 "for_user": "",
 "hide_custom": 0,
 "icon": "heart-handshake",
 "idx": 0,
 "indicator_color": "green",
 "is_hidden": 0,
 "label": "Insurance",
```

**File:** healthcare/healthcare/workspace/insurance/insurance.json (L45-50)
```json
   "label": "Insurance Payor",
   "link_count": 0,
   "link_to": "Insurance Payor",
   "link_type": "DocType",
   "onboard": 0,
   "type": "Link"
```

**File:** healthcare/healthcare/workspace/insurance/insurance.json (L74-79)
```json
   "label": "Insurance Claim",
   "link_count": 0,
   "link_to": "Insurance Claim",
   "link_type": "DocType",
   "onboard": 0,
   "type": "Link"
```

**File:** healthcare/healthcare/workspace/insurance/insurance.json (L84-89)
```json
   "label": "Patient Insurance Policy",
   "link_count": 0,
   "link_to": "Patient Insurance Policy",
   "link_type": "DocType",
   "onboard": 0,
   "type": "Link"
```

**File:** healthcare/healthcare/workspace/insurance/insurance.json (L135-151)
```json
 "number_cards": [
  {
   "label": "Outstanding Claims Value",
   "number_card_name": "Outstanding Claims Value"
  },
  {
   "label": "Paid Claims Value",
   "number_card_name": "Paid Claims Value"
  },
  {
   "label": "Paid Claims",
   "number_card_name": "Paid Claims"
  },
  {
   "label": "Outstanding Claims",
   "number_card_name": "Outstanding Claims"
  }
```

**File:** healthcare/healthcare/workspace/insurance/insurance.json (L158-194)
```json
 "shortcuts": [
  {
   "color": "Grey",
   "doc_view": "List",
   "format": "{}",
   "label": "Eligibility Plan",
   "link_to": "Insurance Payor Eligibility Plan",
   "stats_filter": "[[\"Insurance Payor Eligibility Plan\",\"is_active\",\"=\",1]]",
   "type": "DocType"
  },
  {
   "color": "Orange",
   "doc_view": "List",
   "format": "{}",
   "label": "Insurance Claim",
   "link_to": "Insurance Claim",
   "stats_filter": "[[\"Insurance Claim\",\"status\",\"in\",[\"Draft\",\"Submitted\",null]],[\"Insurance Claim\",\"docstatus\",\"=\",\"1\"]]",
   "type": "DocType"
  },
  {
   "color": "Cyan",
   "doc_view": "List",
   "format": "{}",
   "label": "Coverage",
   "link_to": "Patient Insurance Coverage",
   "stats_filter": "[[\"Patient Insurance Coverage\",\"docstatus\",\"=\",\"1\"],[\"Patient Insurance Coverage\",\"status\",\"in\",[\"Draft\",\"Approved\",\"Partly Invoiced\",null]]]",
   "type": "DocType"
  },
  {
   "color": "Blue",
   "doc_view": "List",
   "format": "{}",
   "label": "Sales Invoice",
   "link_to": "Sales Invoice",
   "stats_filter": "[[\"Sales Invoice\",\"docstatus\",\"=\",\"1\"],[\"Sales Invoice\",\"total_insurance_coverage_amount\",\"is\",\"set\"]]",
   "type": "DocType"
  }
```

**File:** healthcare/healthcare/doctype/insurance_payor_contract/insurance_payor_contract.json (L35-77)
```json
   "fieldname": "insurance_payor",
   "fieldtype": "Link",
   "in_standard_filter": 1,
   "label": "Insurance Payor",
   "options": "Insurance Payor",
   "reqd": 1,
   "search_index": 1
  },
  {
   "fieldname": "default_price_list",
   "fieldtype": "Link",
   "in_standard_filter": 1,
   "label": "Default Price List",
   "options": "Price List",
   "search_index": 1
  },
  {
   "fieldname": "column_break_6",
   "fieldtype": "Column Break"
  },
  {
   "allow_on_submit": 1,
   "default": "1",
   "fieldname": "is_active",
   "fieldtype": "Check",
   "label": "Is Active"
  },
  {
   "fieldname": "start_date",
   "fieldtype": "Date",
   "in_list_view": 1,
   "in_standard_filter": 1,
   "label": "Start Date",
   "reqd": 1
  },
  {
   "fieldname": "end_date",
   "fieldtype": "Date",
   "in_list_view": 1,
   "in_standard_filter": 1,
   "label": "End Date",
   "reqd": 1
  },
```

**File:** healthcare/healthcare/doctype/patient_insurance_coverage/patient_insurance_coverage.json (L1-20)
```json
{
 "actions": [],
 "autoname": "naming_series:",
 "beta": 1,
 "creation": "2020-10-16 11:57:57.744562",
 "doctype": "DocType",
 "editable_grid": 1,
 "engine": "InnoDB",
 "field_order": [
  "naming_series",
  "title",
  "patient",
  "patient_name",
  "gender",
  "birth_date",
  "column_break_4",
  "company",
  "posting_date",
  "status",
  "amended_from",
```

**File:** healthcare/healthcare/doctype/patient_insurance_coverage/patient_insurance_coverage.json (L31-35)
```json
  "insurance_policy",
  "insurance_payor",
  "column_break_10",
  "policy_number",
  "policy_expiry_date",
```

**File:** healthcare/healthcare/doctype/patient_insurance_coverage/patient_insurance_coverage.py (L31-42)
```python
	def validate(self):
		self.validate_insurance_policy()
		self.set_and_validate_template_details()

		if self.status in ["Draft", "Approved"]:
			self.set_insurance_coverage()
			self.set_insurance_price_list_rate()
			self.set_insurance_coverage_details()
			self.set_status()

		self.validate_invoice_details()
		self.set_title()
```

**File:** healthcare/healthcare/doctype/patient_insurance_coverage/patient_insurance_coverage.py (L69-74)
```python
	def set_status(self):
		if self.coverage_amount > 0:
			self.status = "Approved" if self.mode_of_approval == "Automatic" else self.status
		else:
			# Approve only if status manually set as "Approved"
			self.status = "Draft" if self.mode_of_approval == "Automatic" else self.status
```

**File:** healthcare/healthcare/doctype/patient_insurance_coverage/patient_insurance_coverage.py (L249-266)
```python
	def set_insurance_coverage_details(self):
		"""
		Set coverage details (coverage amount, patient payable) based on Insurance Coverage and Item Price
		Retruns True if coverage amount calculated else show alert and return False
		"""
		if self.discount and self.discount > 0:
			self.discount_amount = (flt(self.price_list_rate) * flt(self.discount) * 0.01) * flt(self.qty)
		else:
			self.discount_amount = 0

		self.amount = (flt(self.price_list_rate) * flt(self.qty)) - flt(self.discount_amount)

		if self.coverage and self.coverage > 0:
			self.coverage_amount = flt(self.amount) * flt(self.coverage) * 0.01
		else:
			self.coverage_amount = 0

		self.patient_payable = flt(self.amount) - flt(self.coverage_amount)
```

**File:** healthcare/healthcare/healthcare.py (L83-148)
```python
				"fieldname": "healthcare_insurance_section",
				"fieldtype": "Section Break",
				"insert_after": "is_free_item",
			},
			{
				"fieldname": "coverage_rate",
				"label": "Insurance Coverage Approved Rate",
				"fieldtype": "Currency",
				"insert_after": "healthcare_insurance_section",
				"read_only": True,
				"no_copy": True,
			},
			{
				"fieldname": "coverage_qty",
				"label": "Insurance Coverage Approved Qty",
				"fieldtype": "Float",
				"insert_after": "coverage_rate",
				"read_only": True,
				"no_copy": True,
			},
			{
				"fieldname": "coverage_percentage",
				"label": "Insurance Coverage %",
				"fieldtype": "Percent",
				"insert_after": "coverage_qty",
				"read_only": True,
				"no_copy": True,
			},
			{
				"fieldname": "insurance_coverage_amount",
				"label": "Insurance Coverage Amount",
				"fieldtype": "Currency",
				"insert_after": "coverage_percentage",
				"read_only": True,
				"no_copy": True,
			},
			{
				"fieldname": "healthcare_insurance_col_break",
				"fieldtype": "Column Break",
				"insert_after": "insurance_coverage_amount",
			},
			{
				"fieldname": "patient_insurance_policy",
				"label": "Patient Insurance Policy Number",
				"fieldtype": "Data",
				"read_only": True,
				"insert_after": "healthcare_insurance_col_break",
			},
			{
				"fieldname": "insurance_coverage",
				"label": "Patient Insurance Coverage",
				"fieldtype": "Link",
				"read_only": True,
				"insert_after": "patient_insurance_policy",
				"options": "Patient Insurance Coverage",
				"no_copy": True,
			},
			{
				"fieldname": "insurance_payor",
				"label": "Insurance Payor",
				"fieldtype": "Link",
				"read_only": True,
				"insert_after": "insurance_coverage",
				"options": "Insurance Payor",
				"no_copy": True,
			},
```

**File:** healthcare/healthcare/doctype/insurance_claim/insurance_claim.py (L187-212)
```python
	@frappe.whitelist()
	def get_coverages(self):
		if not self.insurance_payor or not self.company:
			frappe.throw(
				_("Company and Insurance Provider are mandatory"), title=_("Missing Mandatory Fields")
			)

		valid_statuses = ["Partly Invoiced", "Invoiced"]  # allow user selection?

		coverages = frappe.db.sql(
			"""
			SELECT
				pic.name AS insurance_coverage,
				pic.posting_date AS insurance_coverage_posting_date,
				pic.patient AS patient,
				pic.patient_name,
				pic.template_dt,
				pic.template_dn,
				pic.coverage,
				pic.discount,
				pic.coverage_amount,
				pic.discount_amount,
				pic.code_system,
				pic.code_value,
				pic.code_description,
				pic.mode_of_approval,
```

**File:** healthcare/healthcare/doctype/insurance_claim/insurance_claim.js (L44-50)
```javascript
		if (frm.doc.docstatus == 1) {
			if (frm.doc.outstanding_amount > 0) {
				frm.add_custom_button(__("Create Payment Entry"), () => {
					frm.events.make_payment_entry(frm);
				});
			}
		}
```

**File:** healthcare/healthcare/doctype/insurance_claim/insurance_claim.js (L102-126)
```javascript
	fetch_coverages_based_on: function (frm) {
		frm.trigger("get_insurance_coverages");
	},

	get_insurance_coverages: function (frm) {
		if (
			frm.doc.insurance_payor &&
			frm.doc.from_date &&
			frm.doc.to_date &&
			frm.doc.insurance_policy
		) {
			frm.clear_table("coverages");

			frappe.call({
				method: "get_coverages",
				doc: frm.doc,
				freeze: true,
				freeze_message: __("Fetching Coverages"),
				callback: function () {
					frm.refresh_field("coverages");
					frm.trigger("set_totals");
				},
			});
		}
	},
```

**File:** healthcare/healthcare/doctype/insurance_claim/insurance_claim.js (L128-197)
```javascript
	update_status: function (frm) {
		let coverages = frm.get_field("coverages").grid.get_selected_children();

		if (coverages.length <= 0) {
			frappe.show_alert({
				message: __("Please first select the rows you want to update"),
				indicator: "warning",
			});
		} else {
			let d = new frappe.ui.Dialog({
				fields: [
					{
						label: __("Status"),
						fieldname: "status",
						fieldtype: "Select",
						options: "Approved\nError\nRejected",
						reqd: 1,
						onchange: () => {
							if (cur_dialog.fields_dict.status.value == "Approved") {
								cur_dialog.set_df_property(
									"payment_error_reason",
									"hidden",
									true,
								);
								cur_dialog.set_df_property(
									"payment_error_reason",
									"reqd",
									false,
								);
							} else {
								cur_dialog.set_df_property(
									"payment_error_reason",
									"hidden",
									false,
								);
								cur_dialog.set_df_property(
									"payment_error_reason",
									"reqd",
									true,
								);
							}
						},
					},
					{
						label: __("Claim Error / Reject Reason"),
						fieldname: "payment_error_reason",
						fieldtype: "Small Text",
					},
				],
				primary_action_label: __("Update"),
				primary_action: () => {
					let values = d.get_values();

					coverages.forEach(coverage => {
						frappe.model.set_value(coverage.doctype, coverage.name, {
							status: values.status,
							approved_amount:
								values.status == "Approved" ? coverage.claim_amount : 0,
							rejected_amount:
								values.status == "Approved" ? 0 : coverage.claim_amount,
							payment_error_reason: values.payment_error_reason,
						});
					});
					frm.save("Update");

					d.hide();
				},
			});
			d.show();
		}
```

**File:** healthcare/healthcare/doctype/insurance_claim/insurance_claim.json (L331-361)
```json
  },
  {
   "amend": 1,
   "cancel": 1,
   "create": 1,
   "delete": 1,
   "email": 1,
   "export": 1,
   "print": 1,
   "read": 1,
   "report": 1,
   "role": "Accounts User",
   "share": 1,
   "submit": 1,
   "write": 1
  },
  {
   "amend": 1,
   "cancel": 1,
   "create": 1,
   "delete": 1,
   "email": 1,
   "export": 1,
   "print": 1,
   "read": 1,
   "report": 1,
   "role": "Healthcare Administrator",
   "share": 1,
   "submit": 1,
   "write": 1
  }
```
