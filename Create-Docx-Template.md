Pwndoc uses the nodejs library docxtemplater to generate a docx report. Specific documentation can be found on the official site documentation: https://docxtemplater.readthedocs.io/en/v3.1.0/tag_types.html

## Audit Object

Docxtemplater requires an object containing data that will be used in the template document.

### name
Name of the audit

### auditType
Type of the audit. See [Custom Data](https://github.com/pwndoc/pwndoc/wiki/Custom-Data#audit-types)

### location
Location of the audit

### date
Redacting date

### date_start
Start date of the test

### date_end
End date of the test

### company
Object containing:
* **company.name**
* **company.logo** (max width 400px)
* **company.logo_small** (height 37px)

### client
Object containing:
* **client.email**
* **client.firstname**
* **client.lastname**
* **client.phone**
* **client.cell**
* **client.title**

