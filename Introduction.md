# Introduction

## Overview

This document describes the procedures for setting up and maintaining a data warehouse which provides an interface to data from an OpenClinica database.

## Requirements
The OCDM has been implemented to meet the following requirements for working with OpenClinica data:

- Full access; all data from the database available for investigating study or operational outcomes.
- Convenient retrieval; accessible from any client able to communicate with postgres, data transformed into itemgroup tables.
- Secure retrieval; see section *Security Measures*
- Fast updates and retrieval; materialized views used to cache query results, optimised queries and postgres settings.
- Stability; dynamically generated object definitions are set on database creation, permanent objects allow more convenient permissions management.
- Low maintenance; scheduled tasks refresh data and update the database when new studies are created.

## Security Measures
The following configurations have been implemented to contribute to the confidentiality of study data. These should complement institutional policies that govern responsible handling of study data.

- Domain Service Account for OCDM postgres services; allows the use of SSPI authentication for user connections to the database, and allows control over the level of permissions associated with the account running these services.
- SSPI Authentication to OCDM postgres; allows use of AD password management for single sign on for users on the domain.
- TLS Certificate; allows encrypted connections from remote users, and between OC and OCDM.
- OCDM Connection Configuration; requires secure remote connections from users on the domain, from IP addresses in the domain user IP range. Local admin connections require password authentication.
- OCDM User Management; users granted minimum necessary permissions to perform their role tasks.
- Data Access Logging; all connections and statements submitted to OCDM are logged.

## Assumptions
The following assumptions are made:

- A server with an instance of OpenClinica is already installed and running with TLS enabled (referred to as OC).
- A second server is available for setting up the OpenClinica Data Mart (referred to as OCDM).
- Both servers are running Windows Server, and are on the same Active Directory Domain.
- Firewall settings allow connections from OCDM to OC on the port which the OC postgres server listens on.
- Firewall settings allow connections from domain accounts to OCDM on the port which the OCDM postgres server listens on.

In general, the Windows features used have equivalents in Linux, e.g. SSPI functions similarly to GSSAPI. Setting up the above infrastructure and implementing OCDM on Linux is not in the scope of this document.

## Software Dependencies
The following software was current at the time of writing, and is required to complete the setup:

- Postgresql 9.3.5.
- PgAgent 3.4.0.
- Win32 OpenSSL v1.0.0o Light (advanced setup)
- psqlODBC 09_03_0400. (clients)

## Process Flowchart
[[images/sqldatamart_overview.png]]

## Example Output for a Study
[[images/example_output_for_a_study.png]]