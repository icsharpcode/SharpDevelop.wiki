# SelctionManager
ICSharpCode.TextEditor.TextArea.SelectionManager provides following members:

## Methods
<table>
<td>ClearSelection()</td>
<td>Removes the current selection</td>
<tr>
<td>IsSelected(int offset)</td>
<td>Returns true, if the offset offset is in the selected range.</td>
</tr>
</table>

## Properties
<table>
<td>HasSomethingSelected</td>
<td>Returns true, if there is something selected in the TextArea, false if not.</td>
</tr><tr>
<td>SelectedText</td>
<td>Returns the currently selected text.</td>
</tr><tr>
<td>SelectionCollection</td>
<td>A collection of ISelection objects, which each represents a selection. Currently maximal 1 selection is possible.</td>
</tr><tr>
<td>SelectionIsReadonly</td>
<td>Returns true, if the current selection is readonly, false if not.</td>
</tr>
</table>
