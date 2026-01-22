# Bug with profiles in strict syntax mode

This is a minimal example to demonstrate a bug with Nextflow profiles when using strict syntax mode.

To reproduce the issue, run the following command:

```
NXF_SYNTAX_PARSER=v2 NXF_VER=25.12.0-edge nextflow run main.nf -profile test -c test.config
```

This will show the following error:

```
Unknown configuration profile: 'test'
```

Even though the profile `test` is defined in `nextflow.config`, Nextflow fails to recognize it when strict syntax mode is enabled and custom config file is provided.

Command that works:

```
NXF_SYNTAX_PARSER=v2 NXF_VER=25.12.0-edge nextflow run main.nf -profile test
```