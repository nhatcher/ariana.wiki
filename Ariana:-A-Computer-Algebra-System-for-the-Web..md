Right now you can:

1. Define new functions
2. Compute derivatives
3. Print results
4. Plot functions

To interact with Ariana we have a new programming language, the Keith programming language (or simply KPL).
Function definitions are trivial:

```
f(x) = x*sin(x);
g(x) = x*f'(x);
```

Print commands are also straightforward:

```
Print(f(4));
```

Plot commands do have some, very limmited, options:

```
Plot(function-list, options);
```
The options are a comma separated list:

```
xrange=[xmin, xmax], gridlinecolor="#ccc"
```

There are not many options implemented at the moment. This are general options about the grid, axis, numbers, etc.

The `function-list` is either  asingle function or an array of functions. A function is the name of a function and optionally a set of settings for that function (color, thickness, style, ...)

```
Plot(
  [
    {f, color="#4F6BB8", width=8},
    {g, color="red"}
  ],
  xrange=[-5, 3]
);
```

White spaces and new lines do not matter.