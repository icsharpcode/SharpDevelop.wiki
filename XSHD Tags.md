# Nodes
Full list of nodes.

### SyntaxDefinition
It is the root element for the syntax definition. It is compulsory for the syntax highlighter.

#### Attributes
* **name:** The name of the mode. This is used when you, in the defintion of a RuleSet refers to another mode. I.e., one that is defined in an external file. For an example of this see the HTML-Mode that uses the JavaScript-mode this way.
* **extends:** _Optional._ With this you can extend an existing definition. Use the name of the other definition. The HighlightingManager will look for it, but both definition-files must be in the same directory.
* **extensions:** _Optional._ The file extensions that the mode is applicable for. Extensions must be written with lower case and should include the ., as in .txt. If several extensions are applicable they should be separeated with &lsquo;;&lsquo;.

#### Example
`{{<esc><SyntaxDefinition name="Example" extensions=".ex;.ext;.exf" extends="C#">
    <!&ndash;&ndash; definitions ... &ndash;&ndash;>
</SyntaxDefinition>
</esc>`}}

### Environment
Contains a list of "EnvironmentEntry"-Tags or "CustomEnvironmentEntry"-Tags.

### Properties
Contains a list of "Property"-Tags.

### Digits
Defines the rendering of all digits in the definition.

#### Attributes
* **name:** _Optional._ Just sets a name for the element, in case of the &lt;Digits&gt;-Element, set it to "Digits".
* **bold:** _Optional._ Accepts "true" or "false". Defines if the digits are rendered bold or not.
* **italic:** _Optional._ Accepts "true" or "false". Defines if the digits are rendered italic or not.
* **color:** _Optional._ Accepts all color names from System.Drawing.Color. Defines the color of the text.
* **bgcolor:** _Optional._ Accepts all color names from System.Drawing.Color. Defines the color of the background.

#### Example
`{{<esc><Digits name="Digits" bold="false" italic="false" color="DarkBlue" /></esc>`}}
## Rulesets
