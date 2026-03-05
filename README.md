# Demonstrate The Bug

```shell
pip install -e .
rm -fr dist/ build
python setup.py py2app --alias
./dist/pyappbug.app/Contents/MacOS/pyappbug
```

I don't expect to see the `build/` directory in there at all, but instead I see
it *before* the `src/` directory, meaning it doesn't act like an "alias" at
all.
