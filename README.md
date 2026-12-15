# Mainframe Banking Labs

**From legacy systems to modern architecture — a 14-day, hands-on 80/20 learning series.**

Learn mainframe modernization through synthetic banking scenarios, with practical JCL labs, PL/I, VSAM, IMS, transaction banking, General Ledger, Java and .NET comparisons. Designed for developers who want to understand both business logic and the operational contracts around it.

## Start here

| Resource | Contents |
| --- | --- |
| [Course roadmap](Mainframe_Banking_Labs_Roadmap.pdf) | Complete 14-day curriculum, architecture diagrams, scheduling, data access, GL and the MiniBank-360 capstone |
| [Day 1 workbook](Mainframe_Banking_Labs_Day01_Workbook.pdf) | Theory, actual TK5 screenshots, Windows setup, step-by-step JCL lab, FAQ, five MCQs and answer explanations |

Place both PDF files in the same repository directory as this README to keep these relative links working.

## Course roadmap

| Day | Topic | Lab outcome | Status |
| --- | --- | --- | --- |
| 01 | Mainframe fundamentals | Install training environment; submit first JCL and verify RC. | Published |
| 02 | File storage and datasets | Create persistent payment input and output datasets. | Planned |
| 03 | PL/I fundamentals | Write a banking transaction calculation. | Planned |
| 04 | PL/I file handling | Read payment records and produce output. | Planned |
| 05 | JCL fundamentals | Execute a compiled program and bind resources. | Planned |
| 06 | Advanced JCL | Build a multi-step job with conditional execution. | Planned |
| 07 | Scheduling and orchestration | Model end-of-day workflow and dependencies. | Planned |
| 08 | VSAM | Create or simulate an account master. | Planned |
| 09 | IMS database | Model customer and account relationships. | Planned |
| 10 | Transaction banking | Validate and process a synthetic payment file. | Planned |
| 11 | General Ledger | Generate balanced debit and credit postings. | Planned |
| 12 | End-of-day processing | Run a complete banking batch cycle safely. | Planned |
| 13 | Modernization | Map data, operational contracts and execution. | Planned |
| 14 | Capstone and assessment | Explain and demonstrate MiniBank-360 end to end. | Planned |

## Windows lab setup

1. Download the complete [MVS Turnkey 5](https://www.prince-webdesign.nl/tk5) system (Update 6 was used for the recorded lab), and extract it. The distribution page links its manual.
2. Install [wx3270](https://x3270.bgp.nu/) using the project's download links. [Hercules project](https://hercules-390.github.io/html/) documentation is available separately.
3. In Command Prompt, change to the extracted directory and run `mvs.bat`.
4. Connect wx3270 to `127.0.0.1:3270` (check local configuration if different). Follow the workbook for Reset/Clear, training logon, ISPF and PDS allocation.
5. Create `HERC01.BANK.JCL(DAY01)` using the actual qualified dataset name in your system. Edit, save and submit the JCL below.
6. Open SDSF Held Output, select the job, verify RC=0000 and inspect the copied records.

Optional: [IBM Z Xplore](https://www.ibm.com/products/z/resources/zxplore) offers hosted modern mainframe exercises.

## Day 1 — first JCL job

```jcl
//HERC01A JOB (001),'BANK LAB',CLASS=A,MSGCLASS=H
//STEP01   EXEC PGM=IEBGENER
//SYSPRINT DD SYSOUT=*
//SYSUT2   DD SYSOUT=*
//SYSIN    DD DUMMY
//SYSUT1   DD *
TXN001,ACC001,ACC002,2500.00
TXN002,ACC002,ACC003,1000.00
TXN003,ACC001,ACC003,0500.00
/*
```

The recorded lab on MVS TK5 Update 6 produced IEBGENER RC=0000 and read three input records. Verify the three copied records in SYSUT2. This example copies data; it does not post payments, settle funds or update account balances. JOB accounting and output-class settings may need adjustment for your installation. Avoid blindly repeating real financial jobs.

## What makes the course practical?

- Actual terminal screenshots and recovery steps, including locked keyboard, allocation typo (`F8` vs `FB`), duplicate dataset prefix, paste errors and SDSF navigation.
- A bank payment file carried through the execution model, then extended in the planned lessons into account data, double-entry posting and reconciliation.
- Five assessment questions per lesson with explanations; Day 1 is published and the remaining lessons are planned.
- Modernization mappings to Java, .NET, SQL, Spring Batch and orchestration tools, with attention to restartability and audit.

## Suggested repository layout

```text
mainframe-banking-labs/
├── README.md
├── Mainframe_Banking_Labs_Roadmap.pdf
└── Mainframe_Banking_Labs_Day01_Workbook.pdf
```

## Scope and safety

Independent educational material. All accounts and transactions are fictional. Screenshots are from a local training session and have been cropped or redacted where appropriate. Historical MVS is not modern z/OS. Enterprise PL/I and IMS may require separately licensed environments or simulation. Keep the emulator local; never expose default credentials or use real banking data. Third-party tools are not bundled. No repository license has been selected; decide on one before inviting reuse or contributions.

## Author

Bhushan Poojary
