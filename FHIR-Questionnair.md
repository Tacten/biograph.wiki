
Here is a comprehensive guide on how to use the newly implemented FHIR-compliant questionnaire system in ERPNext Healthcare. Following aspect are covered:

1. Creating questionnaire templates
2. Adding questions with various types
3. Setting up conditional logic
4. Creating questionnaire responses
5. Filling out responses
6. Integrating with patient encounters
7. Exporting to FHIR format
8. Importing from FHIR format

Let me structure a detailed guide that explains the full workflow for healthcare practitioners and administrators.


# How to Use the FHIR-Compliant Questionnaire System in ERPNext Healthcare

The newly implemented questionnaire system allows healthcare providers to create structured forms that comply with FHIR standards. Here's a complete guide on how to use this feature:

## 1. Creating Questionnaire Templates

1. **Navigate to Healthcare > FHIR > Healthcare Questionnaire Template**
2. **Click "New"**
3. **Fill in the basic details:**
   - Title (required)
   - Status (draft, active, retired, unknown)
   - Description
   - Purpose
   - FHIR Identifier (for external system integration)
   - Version
   - Publisher
   - Approval Date

## 2. Adding Questions to Templates

In the "Questions" section of the template:

1. **Click "Add Row"** to add a new question
2. **Specify question details:**
   - Link ID (unique identifier for the question)
   - Question Text (the actual question)
   - Question Type (select from available FHIR types)
   - Required (check if the question must be answered)
   - Allows Multiple (check if multiple answers are allowed)
   - Help Text (additional guidance for users)

### Question Types Available:

- **boolean**: Yes/No questions
- **decimal**: For decimal numbers
- **integer**: For whole numbers
- **date**: For date values
- **dateTime**: For date and time values
- **string**: Short text answers
- **text**: Longer text answers
- **url**: For web addresses
- **choice**: Select from predefined options
- **open-choice**: Select from options or enter custom text
- **attachment**: File uploads
- **group**: To organize questions into sections
- **display**: To show text without requiring answers

### For Choice Questions:

1. After selecting "choice" or "open-choice" type, specify options in the "Options" field
2. Each option on a new line
3. For coded values use format: `code: display text` (e.g., `1: Very Poor, 2: Poor, 3: Average`)

## 3. Setting Up Conditional Logic

To make questions appear based on previous answers:

1. In the "Conditional Display" section of a question, check "Has Display Condition"
2. Specify:
   - Depends on Question (linkId of the controlling question)
   - Condition Operator (equals, not-equals, greater-than, less-than, exists)
   - Condition Value (the value that triggers the display)

Example: Show a "Specify medication" question only if "Currently taking medication" is answered "Yes"

## 4. Creating a Questionnaire Response

### Method 1: Direct Creation

1. **Navigate to Healthcare > FHIR > Questionnaire Response**
2. **Click "New"**
3. **Select the Questionnaire Template**
4. **Select the Patient**
5. **Optionally link to an Encounter**
6. System automatically sets:
   - Author (current user)
   - Authored On (current datetime)
   - Status (initially "in-progress")

### Method 2: From Patient Encounter

1. **Open or create a Patient Encounter**
2. **Click "Create Questionnaire Response"**
3. **Select the questionnaire template to use**
4. A new response is created with patient and encounter pre-filled

## 5. Filling Out Responses

1. The system generates a dynamic form based on the template
2. Answer each question in the appropriate format
3. Conditional questions appear/disappear based on your answers
4. All required questions must be answered before submission
5. Click "Save" to save as draft
6. Click "Submit" to finalize the response (changes status to "completed")

## 6. FHIR Integration

### Exporting to FHIR

1. Open a completed Questionnaire Response
2. Click "Export as FHIR"
3. A dialog shows the FHIR-compliant JSON
4. Use "Copy to Clipboard" to copy the FHIR data for external systems

### Importing from FHIR

You can import questionnaire templates from external FHIR systems:

1. Use the API endpoint `[your-site]/api/method/healthcare.fhir.questionnaire.import_fhir_json`
2. Send a POST request with a valid FHIR Questionnaire JSON
3. The system creates a new Healthcare Questionnaire Template

## 7. Usage Examples

### Example 1: Patient Intake Form

Create a questionnaire template with sections for:
- Demographics
- Medical history
- Current medications
- Allergies
- Chief complaint

### Example 2: Depression Assessment (PHQ-9)

Create a questionnaire with nine questions about symptoms of depression, each with scoring options from 0-3, and conditional follow-up questions based on score thresholds.

### Example 3: COVID-19 Screening

Create a questionnaire with yes/no questions about symptoms and exposure, with conditional branching logic based on risk factors.

## 8. Best Practices

1. **Use clear, concise question text**
2. **Organize related questions into groups**
3. **Include help text for complex questions**
4. **Use conditional logic to simplify forms**
5. **Test questionnaires thoroughly before deploying**
6. **Consider translation needs for multilingual facilities**
7. **Create template libraries for commonly used assessments**

By following this guide, you can effectively create, manage, and utilize FHIR-compliant questionnaires in your healthcare practice, improving data collection and standardization while maintaining interoperability with other healthcare systems.
