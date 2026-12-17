# nubih examples

Worked examples for nubih: each one shows a small input with a bom fix problem and the exact report it produces.

## Example 1

```
$ nubih sample1.txt
nubih: element 1: warn (bom fix)
```

Exit status: 1.

## Example 2

```
$ nubih sample2.txt
nubih: element 2: fix (bom fix)
```

Exit status: 1.

## Example 3

```
$ nubih sample3.txt
nubih: element 3: ok (bom fix)
```

Exit status: 0.

