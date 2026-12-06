# EspoCRM extensions : ext-compose – Compose PDF & SMS

**Create, edit and send documents and SMS messages directly from EspoCRM before finalizing them.**

ext-compose is an extension for EspoCRM that enhances the standard document generation and communication workflow by introducing an interactive composition step.

Instead of immediately generating a PDF or sending a message based on a template, ext-compose allows users to review and edit the fully processed content before taking the final action.

It brings greater flexibility and control to everyday EspoCRM operations, allowing users to personalize documents and messages using information already available in EspoCRM.

### Key Features

**1. Compose PDF**

An enhanced alternative to the standard Print-to-PDF functionality.

- **Template processing:** Automatically process EspoCRM PDF templates using the selected EspoCRM record's data.
- **Editable preview:** Open the fully generated content in an editable view before creating the final PDF.
- **Manual adjustments:** Modify text and make last-minute corrections before generating the document.
- **Personalized documents:** Adapt generated content to specific customers, opportunities, cases or other EspoCRM records.
- **On-demand generation:** Generate the final PDF only after reviewing and approving its content.

**2. Compose SMS**

A convenient way to compose and personalize SMS messages directly from EspoCRM.

- **Template processing:** Generate SMS content using EspoCRM templates and EspoCRM record information.
- **Editable message:** Review and modify the generated message before sending it.
- **Personalized communication:** Adapt messages to individual customers and business situations.
- **Direct sending:** Send the composed SMS directly from EspoCRM.
- **Integration:** Requires the [ext-sms-providers](https://github.com/espocrm/ext-sms-providers) extension for EspoCRM.

### Why ext-compose?

Standard EspoCRM templates are excellent for automating document generation and communication, but sometimes the automatically generated content needs a human touch.

ext-compose bridges this gap by introducing an intermediate editing step between template processing and the final action.

Whether you need to adjust a customer document, correct some information, personalize a proposal or adapt an SMS message, ExtCompose gives users the flexibility to make changes before generating or sending the final content.

### Important Notes

- Generated PDF documents are not automatically stored in the EspoCRM database.
- Composed SMS messages are not stored in the EspoCRM database.
- The Compose SMS functionality requires the ext-sms-providers extension.

### Compatibility

- EspoCRM >= V10
- EspoCRM PDF Templates
- ext-sms-providers (required for Compose SMS)

**ext-compose – Automate the process, keep control of the content.**

## License


See the license in `LICENSE` file.
