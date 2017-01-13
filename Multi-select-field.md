## Example

`var itemFlagsField = itemCreationPrompt.newField('multiselect');`
`itemFlagsField.name = 'flags';`
`itemFlagsField.options = {`
   `0:'NONE',`
   `c:'CONTAINER',`
   `w:'WIELD'};`
`itemFlagsField.formatPrompt('What flags should be applied to this item?');`
`itemCreationPrompt.addField(itemFlagsField);`

## Properties
Multi-value select field

prompt: displays prefix, the generates list of options based on contents of field .options property

custom prompt: performs inline replacement on prefix message and displays prefix only if true is passed as the second argument to .formatPrompt()

input sanitation: strips newline and line feed characters, converts user input to lower case

validation: checks if input exists in .options property

validation error: Displays "INPUT is not a valid option"

input caching: pushes each selected value onto the field .value array.