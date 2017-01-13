## Example:

`var characterNameField = loginPrompt.newField('text');
`characterNameField.name = 'name';
`characterNameField.formatPrompt('Character Name:');
`loginPrompt.addField(characterNameField);

## Properties
Single line text field

prompt: adds newline to argument passed to .formatPrompt()

custom prompt: N/A

input sanitization: strips newline and line feed characters

validation: none

validation error: none

input caching: saves sanitized input to .value property of this field.
