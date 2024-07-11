# Relational Queries

Aggregates with large contents can lead to poor performance, if you attempt to fully load the Aggregate when working on it.

A typical example is **Account** and **Payments**, where the **Account** may *own* hundreds (or thousands) of **Payment** objects.

To improve performance, the UI can *lazy-load* the collection property using the `RelationalQuerySpecificationAttribute`.

1. Create a ***context dependent** [`QuerySpecification`](query-specifications)*

    ```csharp
    public class AccountPaymentsQuerySpecification : IQuerySpecification<Payment>👈
    {
        public AccountPaymentsQuerySpecification(DbContext repo)
        {
            _Repo = repo;
        }

        ...

        public Task<IEnumerable<Payment>> GetResultsAsync(Account account)👈
        {
            return _Repo.Payments.Where(p => p.AccountRef.AggregateId == account.Id); 👈
        }
    }
    ```

2. Modify the ***aggregate root*** so that it loads the collection on-demand:
    ```csharp
    public class Account : IAggregateRoot
    {
        ...

        [Relationship(RelationshipType.Owns]]
        [Ui(UiRenderOption.SeparateTabExpanded)]
        [RelationalQuerySpecification(typeof(AccountPaymentsQuerySpecification)]👈
        public ICollection<Payment> Payments { get; set; } = [];
        ...
    }
    ```

## 💡 Developer Tips
`RelationalQuerySpecificationAttribute` reminds you that the property's contents should be stored separately from the main aggregate, and eplicitly loaded when needed.