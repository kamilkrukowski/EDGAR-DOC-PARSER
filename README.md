# EDGAR-DOC-PARSER

> **This project is archived and no longer maintained.**
> Version 0.2.3 is the final release. There will be no further features, bug
> fixes, or security updates. Existing releases remain installable from PyPI.

## Documentation

For more information read our documentation hosted [here.](https://kamilkrukowski.github.io/EDGAR-DOC-PARSER)

## Installation Guide

We are available through [pip.](https://pypi.org/project/edgar-doc-parser/)
```
pip install edgar-doc-parser
```

## Quick Start Guide

### DataLoader
```
from edgar import DataLoader

dataloader = edgar.DataLoader(tikrs=['nflx'], document_type='8-K', data_dir='data')

for text_8k in dataloader[:3]:
  print(text_8k)
```

## Currently Support Filing Types

* 10-Q
* 8-K

No further filing types will be added.
