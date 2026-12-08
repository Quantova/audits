# Quantova Security Audits

This repository holds the independent security assessments of the Quantova post quantum Layer 1 stack.

## Quantova Chain Security Assessment Report

An independent assessment of the Quantova core protocol by NioLabs, prepared for Quantova.

Reference NL/QTV/2026/12. Version 1.0 Final. Report date 8 December 2026. Assessment period 12 October to 8 December 2026. The review was carried out by six independent cryptographers.

### Result

No fund draining or chain halt vulnerability was found to be exploitable against a running Quantova node at the audited commits. The review recorded seven informational items and nothing of higher severity.

* Critical 0
* High 0
* Medium 0
* Low 0
* Informational 7

Three of the informational items are resolved and verified and four are being implemented. Two of the seven were first rated Critical and High and were then recorded as Informational once the review confirmed they are not reachable on a running node.

### Scope

The assessment covered twelve core Rust repositories, around 218,000 lines of code, at the commits listed in the report. It was measured against NIST FIPS 202, 203, 204 and 205, NIST FIPS 180 and CNSA 2.0.

### Read the report

The full signed report is in this repository as [the signed assessment](NioLabs-Quantova-Chain-Security-Assessment-Report.pdf).

It is also published by the auditor at https://niolabs.io/reports
