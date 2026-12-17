# tuzot-escape-lint examples

Worked examples for tuzot-escape-lint: each one shows a small input with a escape lint problem and the exact report it produces.

## Example 1

```
$ tuzot-escape-lint sample1.txt
tuzot-escape-lint: setting 1: fix (escape lint)
```

Exit status: 1.

## Example 2

```
$ tuzot-escape-lint sample2.txt
tuzot-escape-lint: setting 2: warn (escape lint)
```

Exit status: 1.

## Example 3

```
$ tuzot-escape-lint sample3.txt
tuzot-escape-lint: setting 3: ok (escape lint)
```

Exit status: 0.

