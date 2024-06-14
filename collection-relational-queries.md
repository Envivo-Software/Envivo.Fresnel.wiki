# Relational Queries

Aggregates with large contents can lead to poor performance, if you attempt to fully load the Aggregate when working on it.

A typical example is **Payment Account** and **Payments**, where the **Payment Account** may *own* hundreds (or thousands) of **Payment** objects.

To improve performance, the UI can *lazy-load* the collection property using the `RelationalQueryAttribute`.

1. Create a ***context dependent** [`QuerySpecification`](query-specifications)*

```csharp
public class PaymentAccountPaymentsQuerySpecification : IQuerySpecification<Payment>👈
{
    public PaymentAccountPaymentsQuerySpecification(DbContext myRepo)
    {
        _Repo = myRepo;
    }

    ...

    public Task<IEnumerable<Payment>> GetResultsAsync(PaymentAccount account)👈
    {
        return myRepo.Payments.Where(p => p.AccountId == account.Id); 👈
    }
}
```

2. Modify the Aggregate Root so that it loads the collection on-demand:
```csharp
public class Payment: IAggregateRoot
{
   ...

   [Relationship(RelationshipType.Owns]]
   [Ui(UiRenderOption.SeparateTabExpanded)]
   [RelationalQuery(typeof(PaymentAccountPaymentsQuerySpecification)]👈
   public ICollection<Payment> Payments { get; set; } = [];
   ...
}
```

## 💡 Developer Tips
`RelationalQueryAttribute` reminders you that the property's contents should be stored separately from the main aggregate, and eplicitly loaded when it's needed.