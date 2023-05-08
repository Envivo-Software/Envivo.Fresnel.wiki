# Methods

Class Methods play a pivotal role: provide access to _domain logic_ explicitly tied to an entity. Methods appear as _action buttons_ in the lower part of the explorer:

![](images/image-68-1024x443.png)

Following standard .NET scoping rules, only public methods are visible.

## Methods without parameters

When the action button is clicked, the method is executed immediately. No results are show in the UI, but a message is added in the Message Panel.

## Methods that return values

If the method returns a primitive value, the result is shown in the Message Panel.

If the method returns an object, the result is shown in a new Explorer panel. You can explore and navigate that object just like any other.

## Methods with parameters

When the button is clicked, a dialog appears with placeholders for the parameters:

![](images/image-38.png)

After the parameters are provided, the user can click the **Execute** button to run the method.

## Methods with dependencies

In some cases, a method may require an [external dependency](dependencies-and-services) (for example, a complex computation that has various rules). If a method has a parameter of the same type as the dependency, that dependency will be injected in.

In the following example, our **ShoppingCart** class has a method that accepts an **OrderBuilder** parameter:

```csharp
/// <summary>
/// Places this order
/// </summary>
/// <param name="orderBuilder">The domain service that creates an Order</param>
/// <returns></returns>
public Order ConfirmAndPlaceOrder(OrderBuilder orderBuilder)
{
    var newOrder = orderBuilder.CreateOrder(this);
    return newOrder;
}
```

Clicking the **“Confirm And Place Order”** button would execute this method immediately, without prompting for a value.

## Methods with dependencies _and_ Parameters

Note that dependencies can be mixed with regular parameters. In the following example, the **orderBuilder** is injected automatically, but you would be prompted for the **placementDate** value:

```csharp
/// <summary>
/// Places this order
/// </summary>
/// <param name="orderBuilder">The domain service that creates an Order</param>
/// <param name="placementDate">Used to override the date of the order</param>
/// <returns></returns>
public Order ConfirmAndPlaceOrder(OrderBuilder orderBuilder, DateTime? placementDate)
{
    var newOrder = orderBuilder.CreateOrder(this);
    if (placementDate != null)
    {
        newOrder.PlacementDate = placementDate.Value;
    }
    return newOrder;
}
```

![](images/image-70.png)

Using clearly defined dependencies improves the overall domain model, which in turn builds a richer ubiquitous language.

*Copyright © 2022-2023 Envivo Software*