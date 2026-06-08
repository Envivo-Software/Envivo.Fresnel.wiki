# Command Objects

Sometimes, you need **Methods** whose parameter selections are dependent on another parameter.

An example might involve two object parameters, where the selection of the first parameter affects the available objects in the *second* parameter. 

This is where a **Command Object** would be used.  Instead of using a *Method* that has *Parameters*, we use a *Command Object* that has *Properties* (where each property represents the original parameter).  Here is an example:

```csharp
public class CommandSampleWithObjects : ICommandObject  //👈
{
    public Guid Id { get; init; }

	/// <remarks>
	/// You cannot add, remove, or clear this set
	/// </remarks>
    [AllowedOperations(canAdd: false, canRemove: false, canClear: false)]
    public ICollection<BasicObject> AllAvailableObjects { get; } = [];

    /// <summary>
    /// Items selected from this set are not available in Set B
    /// </summary>
	/// <remarks>
	/// You cannot add items to this set, but you can modify them
	/// </remarks>
    [FilterQuerySpecification(typeof(SetA_QuerySpecification))]
    [UI(UiRenderOption.InlineSimple, preferredControl: UiControlType.Select)]
    [AllowedOperations(canAdd: false, canModify: true)]
    public BasicObject SelectionA { get; set; }

    /// <summary>
    /// Items selected from this set are not available in Set A
    /// </summary>
    [FilterQuerySpecification(typeof(SetB_QuerySpecification))]
    [UI(UiRenderOption.InlineSimple, preferredControl: UiControlType.Select)]
    [AllowedOperations(canAdd: false, canModify: true)]
    public BasicObject SelectionB { get; set; }

    /// <summary>
    /// Executes the command when SelectionA and SelectionB have values
    /// </summary>
    [Visible(false)]
    public bool IsReadyToExecute => (SelectionA != null && SelectionB != null);

    public void Execute() //👈
    {
        // TODO: Perform some logic using the 'parameters' (i.e. the properties on this object)
    }
}
```

Whenever this object is created in the mode, it is rendered as an interactive dialog:

![](images/command-objects.png)