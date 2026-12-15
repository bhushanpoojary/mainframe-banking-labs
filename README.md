# Mainframe Banking Labs

**Learn mainframe modernization through hands-on transaction banking exercises using the 80/20 approach.**

A 14-day learning series for Java, .NET and other software developers who want to understand legacy banking workloads, from JCL and PL/I to VSAM, IMS, General Ledger and safe modernization patterns.

## Start here

| Resource | Description |
| --- | --- |
| [Course roadmap](docs/course-roadmap.pdf) | 14-day syllabus, banking capstone and modernization mappings |
| [Day 1 workbook](docs/day-01-workbook.pdf) | Mainframe fundamentals, Windows setup, JCL lab, practical FAQ and assessment answer key |
| [DAY01.jcl](labs/day-01/DAY01.jcl) | First executable training job: copy three synthetic payment records to JES spool |

## Roadmap

| Day | Topic |
| --- | --- |
| 01 | Mainframe fundamentals and first JCL job |
| 02 | Datasets, storage and record formats |
| 03 | PL/I fundamentals |
| 04 | PL/I file input and output |
| 05 | JCL fundamentals |
| 06 | Multi-step JCL and failure handling |
| 07 | Scheduling and job dependencies |
| 08 | VSAM |
| 09 | IMS hierarchical database |
| 10 | Transaction banking |
| 11 | General Ledger |
| 12 | End-of-day processing and recovery |
| 13 | Modernization patterns |
| 14 | MiniBank-360 capstone and final assessment |

## First lab: Windows setup

- [MVS Turnkey 5](https://www.prince-webdesign.nl/tk5) with the Hercules emulator
- [wx3270 / wc3270 terminal client](https://x3270.bgp.nu/)
- Optional: [IBM Z Xplore](https://www.ibm.com/products/z/resources/zxplore) for hosted exercises

Follow the workbook to allocate an FB/80 PDS, create the DAY01 member, save the supplied JCL, submit it, and inspect the job in SDSF. Adjust JOB parameters, dataset names and classes for your installation. Use the TK5 manual for local training credentials and keep the environment private.

**Day 1 lab result:** IEBGENER completed with RC=0000 and read three records on a local MVS TK5 Update 6 environment. Verify the copied output in SYSUT2 as the final lab check. This job does not post payments or update account balances.

## Scope

This is an independent educational repository, not production banking software. All examples use fictional accounts and synthetic transactions. Historical MVS is not modern z/OS; Enterprise PL/I, IMS and other licensed components may require a separate environment or simulation. Modernization mappings are illustrative, not guaranteed one-to-one replacements. Later lessons are planned, not yet published.

## Author

Bhushan Poojary

## License

A license has not yet been selected. Choose an appropriate license before inviting reuse or contributions. Third-party tools are not bundled and retain their own licenses.
