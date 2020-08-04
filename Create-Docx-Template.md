Pwndoc uses the nodejs library docxtemplater to generate a docx report. Specific documentation can be found on the official site documentation: https://docxtemplater.readthedocs.io/en/v3.1.0/tag_types.html

## Audit Object

Docxtemplater requires an object containing data that will be used in the template document.

### name
Name of the audit
> Use in template document: `{name}`

### auditType
Type of the audit. See [Custom Data](https://github.com/pwndoc/pwndoc/wiki/Custom-Data#audit-types)
> Use in template document: `{auditType}`

### location
Location of the audit
> Use in template document: `{location}`

### date
Redacting date
> Use in template document: `{date}`

### date_start
Start date of the test
> Use in template document: `{date_start}`

### date_end
End date of the test
> Use in template document: `{date_end}`

### language
Locale of Audit. [Custom Data](https://github.com/pwndoc/pwndoc/wiki/Custom-Data#languages)
> Use in template document. Exemple of conditionnal tag:
>```
>{#language == 'en'}English{/language == 'en'}
>```

### company
Object containing:
* **company.name**
* **company.logo** (max width 400px)
* **company.logo_small** (height 37px)
> Use in template document. Exemples with image tag:
>```
>{company.name}
>// Image tags must be the only thing in the paragraph
>{%company.logo} // OK
>Image: {%company.logo} // NOT OK
>```

### client
Object containing:
* **client.email**
* **client.firstname**
* **client.lastname**
* **client.phone**
* **client.cell**
* **client.title**

### collaborators
Array of Objects:
* **collaborators[i].username**
* **collaborators[i].firstname**
* **collaborators[i].lastname**
* **collaborators[i].role**

### creator
Object:
* **creator.username**
* **creator.firstname**
* **creator.lastname**
* **creator.role**

### scope
Array of Strings:
* **scope[i]**
* **scope[i+1]**

### summary
Executive Summary. Array of Objects:
* **summary[i].text**
* **summary[i].images** (Array of images in base64)

### findings
List of findings. Array of Objects:
* **findings[i].title**
* **findings[i].vulnType**
* **findings[i].description**
* **findings[i].observation**
* **findings[i].remediation**
* **findings[i].remediationComplexity** (Number 1-3)
* **findings[i].priority** (Number 1-4)
* **findings[i].references** (Array of String)
* **findings[i].cvssv3**
* **findings[i].cvssScore**
* **findings[i].cvssSeverity**
* **findings[i].poc**
* **findings[i].affected**
* **findings[i].status** (Number 0:done, 1:redacting)
* **findings[i].category**