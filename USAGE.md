# huveb usage

Use huveb when you want slash norm on file paths to fail loudly in CI instead of quietly in production.

```sh
python -m huveb sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
