# PEP specification

*Portable Encapsulated Projects* (*PEP* for short) is a standard way to describe the samples in a project. A PEP is made of a sample table and a project config file. Tools that read PEPs share one metadata format, so you can describe your project once and use it with many tools.

These pages hold the formal specification, guides for writing your own PEP, and pointers to the software that reads PEPs.

## Where to look

- [A simple example](simple-example.md) shows you how to write your first PEP. Start here if you are new to PEP.
- [PEP specification](specification.md) is the formal definition of the project config file and the sample table.
- [Rationale](rationale.md) explains why the specification exists and what problem it solves.
- The how-to guides each cover one task, such as [specifying multi-value attributes](howto-multi-value-attributes.md), [storing many projects in one file](howto-amendments.md), or [validating a PEP](howto-validate.md).
- [peppy](peppy.md) and [pepr](pepr.md) are the Python and R packages that read PEPs.
- [Changelog](changelog.md) lists what changed in each version of the specification.
