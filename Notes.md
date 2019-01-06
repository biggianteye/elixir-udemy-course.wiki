# Module name in `iex`

Early on he says that typing the module name into `iex` will echo it back to show that the module has been loaded but actually typing in any arbitrary name will also echo it, so what is actually happening?

```
iex(1)> Cards
Cards
iex(2)> Foo
Foo
iex(3)>
```

# Pipe operator

In Section 2 Lecture 22 function calls are combined together by introducing the pipe operator.

My initial attempt at combining function calls looked like this:

```erlang
deal(shuffle(create_deck()), hand_size)
```

This is functionally equivalent to the piped version:

```erlang
create_deck()
|> shuffle()
|> deal(hand_size)
```

It's unclear at this point why the piped version should be used rather than the nested version (other than a slight readability improvement in this instance). What are the other benefits of the pipe operator?

# Function name resolution

In Section 2 Lecture 22, a function calls other functions in the module. They are done in this way with the module name explicitly given:

```erlang
Cards.create_deck
|> Cards.shuffle
|> Cards.deal(hand_size)
```

The following version without the module name also works:

```erlang
create_deck()
|> shuffle()
|> deal(hand_size)
```

The compiler does not complain about either version, so clearly the module name is not needed (at least within the scope of the module itself). How does elixir handle scoping and name resolution? Why doesn't the compiler complain about the redundant module name?