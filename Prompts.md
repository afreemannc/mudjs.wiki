Prompts are a way for developers to build text-based forms. 

## Usage

Start by creating a new prompt. Pass in the session object and a function to call when the last field in the prompt has been completed.

    `// Create a new prompt`
    `var myPrompt = Prompt.new(session, my.completionCallbackFunction);`
  
    `// Define one or more fields as needed:`
    `// create a new text field:`
    `var myTexField = myPrompt.newField('text');`

    `// Set field properties`
    `myTextField.name = 'mytextfield';`
    `// Configure what text is displayed to the user for this field`
    `myTextField.formatPrompt('My Text Field:');`

    `// Add the field to prompt`
    `myPrompt.addField(myTextField);`

    `//Lastly, run the prompt .start() method to begin prompting the user for input.`
    `myprompt.start();`

## Field Types

Currently supported:

  - [[text|Text-field]]: plaintext field, only accepts one line of input.
  - [[select|Select-field]]: select field, only accepts input from pre-defined list of options
  - [[multitext|Multitext-field]]: multi-line text field. Accepts one or more lines of text. (@@ to end input)
  - [[multiselect|Multiselect-field]]: select field, accepts one or more input options from predefined list
  - [[value|Value-field]]: hidden field designed to pass a set value straight through to fieldValues
  - int: single value numeric field
  - dice: text field that accepts dice format (<number of>d<dice size> ex: 2d6)
  - fieldgroup: a logical grouping of fields that have data stored in a group and accept multiple values.

## Conditional fields

### Example

### Multiple field conditions

### Chaining conditionals

## Field Groups

## Overriding standard field behavior

## Creating a new field type