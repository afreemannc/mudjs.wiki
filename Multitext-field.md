## Example
`var roomDescriptionField = roomCreationPrompt.newField('multitext');`
`roomDescriptionField.name = 'description';`
`roomDescriptionField.formatPrompt('Describe this room in detail.');`
`roomCreationPrompt.addField(roomDescriptionField);`

## Properties
Multi-line text field

prompt: displays prefix plus (@@ to end)

Custom prompt: N/A

input sanitation: none

validation: checks for @@, ends input if found

validation error: none

input caching: concatinates any lines input