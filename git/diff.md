# git diff
**Hunk** is a blocks of changes and has following format:
```
@@ -line number[,context] +line number[, context] @@
...
```

The `context` number is optional but it is always included in when using `git-diff`.<br>

<br>

**Example**:
```
@@ -75,6 +103,8 @@
 foo
 bar
 baz
+line1
+line2
 more context
 and more
 and still context
```

- `-75` - means the *hunk* begins at the line number `75` in the **original** file;
- `6` - the size of *hunk* is `6` lines in the **original** file;
- `+103` - means the *hunk* begins at the line number `103` in the **resulting** file after all changes;
- `8` - the size of *hunk* is `8` lines in the **resulting** file after all changes;


<br>

The `git diff` lists all *hunks*.<br>

<br>

Options:
- `git diff ref` shows changes between the **working tree** and the **index** by default, if `ref` is **omitted** `HEAD` is used;
- `git diff --cached ref` shows changes between the **index** and **commit** `ref`, if `ref` is **omitted** `HEAD` is used;
- `git diff ref1 ref2` shows **diff** between `ref1` and `ref2`;
- `git diff ref1 ref2 -- <path>` shows **diff** between `ref1` and `ref2` for specific file `<path>`;
- `git diff --name-only ref1 ref2` shows **only changed files** between `ref1` and `ref2`;
