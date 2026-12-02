# scoop-bucket

[![Tests](https://github.com/simnv/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/simnv/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/simnv/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/simnv/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [`sect`](https://github.com/simnv/sect), a Cisco-style `| section` filter for text, JSON, YAML, TOML and XML.

## Install

```pwsh
scoop bucket add simnv https://github.com/simnv/scoop-bucket
scoop install simnv/sect
```

The package installs two commands: `sect` and `section`.

## Updates

The Excavator workflow checks for a new `sect` release every 4 hours and updates `bucket/sect.json`.
