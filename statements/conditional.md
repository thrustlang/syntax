<img src= "https://github.com/thrustlang/.github/blob/main/assets/logos/new%20logo/thrustlang-logo-banner-text-italic.png" alt= "logo" style= "width: 80%; height: 80%;"></img>

# Conditionals

<img src= "https://github.com/thrustlang/.github/blob/main/assets/standard-text-separator.png" alt= "standard-separator" style= "width: 1hv;"> </img>

The ``if`` statement runs a block when a condition is true. It can be chained with ``else if`` and given a fallback with ``else``.

```thrust
if value > 10 {
    // runs when value > 10
} else if value > 5 {
    // runs when value > 5 and the first check failed
} else {
    // runs in any other case
}
```

The condition does not need parentheses. Each ``else if`` carries its own condition.

```thrust
if result >= 0 {
    print("found\n");
} else if result == -1 {
    print("missing\n");
} else {
    print("not found\n");
}
```

Branches can hold either a block or a single statement.

```thrust
if value == 0 return 0;
else return 1;
```

The logical words ``and`` and ``or`` work as alternatives to the ``&&`` and ``||`` operators, and they combine in the same condition.

```thrust
if value > 0 and value < 100 {
    // runs when value is between 1 and 99
} else if value == 0 or value == 100 {
    // runs at the boundaries
}
```

This syntax is **stable**.
