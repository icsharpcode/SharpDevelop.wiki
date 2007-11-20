# Nodes
Full list of nodes.

## SyntaxDefinition
It is the root element for the syntax definition. It is compulsory for the syntax highlighter.

### Attributes
* **name:** Used to identify the syntax highlighting with the editor.
* **extends:** _Optional._ With this you can extend an existing definition. Use the name of the other definition. The HighlightingManager will look for it, but both definition-files must be in the same directory.
* **extensions:** _Optional._ Defines a list of file extensions to which the editor should attach the highlighting.

### Example
`{{<esc><SyntaxDefinition name="Example" extensions=".ex;.ext;.exf" extends="C#">
    <!&ndash;&ndash; definitions ... &ndash;&ndash;>
</SyntaxDefinition>
</esc>`}}

