## Example

`var startSelectField = startPrompt.newField('select');`
`startSelectField.name = 'startMode';`
`startSelectField.options = {l:'Login', c:'Create', q:'Quit'};`
`startSelectField.formatPrompt('Welcome, what would you like to do?');`
`startPrompt.addField(startSelectField);`

## Properties
Single select field

prompt: displays prefix, then generates list of options based on contents of field .options property

Custom prompt: performs inline replacement on prefix message and displays prefix only if true is passed as the second argument to .formatPrompt()

input santization: strips newline and line feed characters, converts user input to lower case

validation: checks if input exists in .options property.

validation error: Displays "INPUT is not a valid option"

input caching: saves value associated with INPUT key in options array (ex options = {a:'apple', b:'bacon'}; input 'a' saves 'apple')