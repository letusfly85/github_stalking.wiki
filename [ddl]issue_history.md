```elixir
table = :ets.new(:issue_history, [:id, :repo, :number, :title, :summary])
```

```elixir
:ets.insert table, {:letusfly85, %{id: 1, number: 2}}
```