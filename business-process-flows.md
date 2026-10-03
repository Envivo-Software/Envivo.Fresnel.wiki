# Business Process Flows

A **Business Process Flow** guides users through a piece of work, one phase at a time. It's made of three parts:

| Part | Interface | Purpose |
|---|---|---|
| **Process** | `IProcess` | The overall journey (e.g. "New sales order"). It's an Aggregate Root. |
| **Stage** | `IStage` | A phase of the process (e.g. "Payment Processing"). |
| **Step** | `IStep` | A unit of work within a stage (e.g. "Apply Discounts"). |

Stages and Steps run in ascending `SequenceOrder`. A user can't move past a Stage until it's **Completed**.

![](images/business-process-flow-overview.png)

### Defining Steps

Each Step holds the data for one unit of work, plus the **rules** that data must satisfy. Implement `IStep`, and use the `Evaluate` extension method to check the rules and update the state:

```csharp
public class ApplyDiscountsStep : IStep
{
    public Guid Id { get; init; }
    public IAudit Audit { get; init; } = new Audit();
    public int SequenceOrder { get; init; }
    public string Name { get; init; } = string.Empty;
    public string Description { get; init; } = string.Empty;
    public StepState CurrentState { get; private set; } //👈 Only rules can change this

    public string DiscountCode { get; set; } = string.Empty;

    public decimal DiscountAmount { get; set; }

    /// <summary>Why the discount was given (required if no code is used).</summary>
    [UI(preferredControl: UiControlType.TextArea)]
    public string Reason { get; set; } = string.Empty;

    /// <summary>Manager who approved the discount.</summary>
    public string ApprovedBy { get; set; } = string.Empty;

    private IEnumerable<(bool IsValid, string Error)> Rules() => //👈
    [
        (DiscountAmount >= 0, "Discount cannot be negative"),
        (DiscountAmount == 0 || !string.IsNullOrWhiteSpace(DiscountCode) || !string.IsNullOrWhiteSpace(Reason), "A discount code or reason is required"),
        (DiscountAmount == 0 || !string.IsNullOrWhiteSpace(ApprovedBy), "Discounts require approval"),
    ];

    public Task<Assertion> ValidateAsync(CancellationToken cancellationToken = default)
        => Task.FromResult(this.Evaluate(Rules(), StepState.Validated, s => CurrentState = s)); //👈

    public Task<Assertion> CompleteAsync(CancellationToken cancellationToken = default)
        => Task.FromResult(this.Evaluate(Rules(), StepState.Completed, s => CurrentState = s)); //👈
}
```

Each rule is a simple pair: a condition that must be `true`, and the message shown when it isn't. All failing messages are reported together:

![](images/business-process-flow-step-errors.png)

Use `[Display(GroupName = "...")]` to arrange larger Steps into sections:

```csharp
[Display(GroupName = "Card")] //👈
public string CardholderName { get; set; } = string.Empty;
```

### Defining Stages

Implement `IStage`. A Stage can capture its own data, with its own rules. The `EvaluateAsync` extension method checks these **before** the Stage's Steps, which are then checked in sequence order:

```csharp
public class OrderReceivedStage : IStage
{
    // Id, Audit, SequenceOrder, Name, Description, and Steps, as for Steps above
    ...
    public StageState CurrentState { get; private set; }

    public string ContactDetails { get; set; } = string.Empty;

    public string BusinessType { get; set; } = string.Empty;

    private IEnumerable<(bool IsValid, string Error)> Rules() => //👈
    [
        (!string.IsNullOrWhiteSpace(ContactDetails), "Contact details are required"),
        (!string.IsNullOrWhiteSpace(BusinessType), "Business type is required"),
    ];

    public Task<Assertion> ValidateAsync(CancellationToken cancellationToken = default)
        => this.EvaluateAsync(Rules(), StageState.Validated, s => CurrentState = s, cancellationToken);

    public Task<Assertion> CompleteAsync(CancellationToken cancellationToken = default)
        => this.EvaluateAsync(Rules(), StageState.Completed, s => CurrentState = s, cancellationToken); //👈
}
```

> ⚠️ Always implement `CompleteAsync`. `IStage` has no way to change `CurrentState`, so only your code can mark the Stage as Completed. Something must also *call* it: in this sample, `AdvanceToNextStageAsync` and `FinishProcessAsync` do.

#### Rules that span several Steps

A Step can only see its own data. If a rule compares values across Steps, put it on the **Stage**:

```csharp
private IEnumerable<(bool IsValid, string Error)> Rules()
{
    var confirm = Steps.OfType<ConfirmAmountStep>().Single();
    var authorise = Steps.OfType<AuthorisePaymentStep>().Single();

    yield return (authorise.Amount == confirm.ActualAmount, "Authorised amount must match the confirmed amount"); //👈
}
```

Rules that span several **Stages** belong on the Process (see below).

#### How states change

| Action | Rules pass | Rules fail |
|---|---|---|
| **Validate** | → `Validated` (a `Completed` item stays `Completed`) | → `InProgress` |
| **Complete** | → `Completed` | → `InProgress` |

When completing a Stage, its Steps complete in order. If one fails, the Steps after it are left alone.

> 💡 Every Step and Stage repeats the same properties and methods. If that bothers you, move them into your own base classes.

### Defining the Process

Implement `IProcess`. You decide how users navigate between Stages, and what happens when the Process finishes:

```csharp
[UiExplorer(preferredSize: UiExplorerSize.FullScreen)] //👈 Processes need room
public class SalesOrderProcess : IProcess
{
    ...

    public async Task<Assertion> AdvanceToNextStageAsync(CancellationToken cancellationToken = default)
    {
        var completion = await CurrentStage.CompleteAsync(cancellationToken); //👈 Completes the Stage and its Steps
        if (completion.HasFailed)
            return completion;

        var next = Stages
            .OrderBy(s => s.SequenceOrder)
            .FirstOrDefault(s => s.CurrentState != StageState.Completed);

        if (next != null)
            _CurrentStage = next;

        return Assertion.Pass;
    }

    public async Task<Assertion> MoveToStageAsync(IStage stage, CancellationToken cancellationToken = default)
    {
        if (!Stages.Contains(stage))
            return Assertion.Fail(new ArgumentException("Stage does not belong to this process.", nameof(stage)));

        var preceding = Stages
            .OrderBy(s => s.SequenceOrder)
            .TakeWhile(s => s != stage);

        var completion = await CompleteInOrderAsync(preceding, cancellationToken); //👈 Complete earlier Stages if possible
        if (completion.HasFailed)
            return completion;

        _CurrentStage = stage;
        return Assertion.Pass;
    }

    public async Task<Assertion> FinishProcessAsync(CancellationToken cancellationToken = default)
    {
        var completion = await CompleteInOrderAsync(Stages.OrderBy(s => s.SequenceOrder), cancellationToken); //👈 Complete anything outstanding
        if (completion.HasFailed)
            return completion;

        var result = new[]
        {
            await ((IProcess)this).ValidateAllAsync(cancellationToken), //👈 Data may have changed since completion
            Rules().ToAssertion($"Process '{Name}'"),                    //👈 Rules that span several Stages
        }
        .Consolidate();

        if (result.HasFailed)
            return result;

        // Create your real Aggregates and Domain Events here
        return Assertion.Pass;
    }

    private async Task<Assertion> CompleteInOrderAsync(IEnumerable<IStage> stages, CancellationToken cancellationToken)
    {
        foreach (var stage in stages.Where(s => s.CurrentState != StageState.Completed).ToList())
        {
            var completion = await stage.CompleteAsync(cancellationToken);
            if (completion.HasFailed)
            {
                _CurrentStage = stage; //👈 Take the user to the problem
                return completion;
            }
        }

        return Assertion.Pass;
    }

    private IEnumerable<(bool IsValid, string Error)> Rules()
    {
        var steps = Stages.SelectMany(s => s.Steps).ToList();
        var order = steps.OfType<RecordOrderStep>().Single();
        var discounts = steps.OfType<ApplyDiscountsStep>().Single();
        var confirm = steps.OfType<ConfirmAmountStep>().Single();

        yield return (confirm.ExpectedAmount == order.Subtotal - discounts.DiscountAmount, "Expected amount must equal the order subtotal less discounts");
    }
}
```

> 💡 The Process is only a *guide*. Use `FinishProcessAsync` to turn the captured data into real domain objects (e.g. an `Order` and a `PaymentAuthorised` event).

### Creating a Process

Use an `IFactory<T>` to assemble the Stages and Steps:

```csharp
public class SalesOrderProcessFactory : IFactory<SalesOrderProcess>
{
    public SalesOrderProcess Create()
    {
        var stages = new List<IStage>
        {
            new OrderReceivedStage
            {
                Id = Guid.NewGuid(),
                SequenceOrder = 1, //👈
                Name = "Order Received",
                Steps = [ new RecordOrderStep { Id = Guid.NewGuid(), SequenceOrder = 1, Name = "Record Order" } ]
            },
            ...
        };

        return new SalesOrderProcess
        {
            Id = Guid.NewGuid(),
            Stages = stages,
            CurrentStage = stages.OrderBy(s => s.SequenceOrder).First()
        };
    }
}
```

When you run the prototype, the user can work through each Stage, and will see any errors as they go:

![](images/business-process-flow-running.png)