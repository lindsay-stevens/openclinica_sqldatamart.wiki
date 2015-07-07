# Setup for User Client Connections

## ODBC Connections
Many applications can use ODBC to communicate with postgres, such as MS Office, LibreOffice, Stata, SAS, etc. LibreOffice includes the necessary ODBC and JDBC drivers; however most other applications will require a driver to be installed, in this case psqlODBC.

### Install psqlODBC Driver
The installer should install both 32bit (*PostgreSQL Unicode*) and 64bit (*PostgreSQL Unicode(x64)*) drivers on a 64bit system, or just 32bit on a 32bit system. The release cycle for psqlODBC generally follows that of postgres which is approximately annually, so clients should update their version accordingly.

When creating a connection, the driver bits should only be relevant if the application is 32bit, as a 32bit application will not be able to use the 64bit driver. 64bit applications are usually able to use either the 64bit or 32bit driver.

- Install using the windows installer from postgresql.org.

#### Viewing ODBC Driver Details on Windows
On Windows 7 64bit, the default ODBC driver viewer (Start ; Programs ; Administrative Tools ; Data Sources (ODBC)) shows only the 64bit drivers, using the following executable:

```
C:\Windows\SysWOW64\odbcad32.exe
```

To view the 32bit driver, use the 32bit driver manager at:

```
C:\Windows\System32\odbcad32.exe
```

### Create Copy of OCDM postgres TLS Certificate
To facilitate secure connections, clients require a copy of the *root.crt* file to verify the OCDM server certificate.

- Copy the OCDM *root.crt* to the following directory, substituting *ClientUserName* for the client user name:

```
C:\Users\ClientUserName\AppData\Roaming\postgresql\root.crt
```

### Create hosts Record for OCDM postgres
This step may not be required in your environment. MS Access seems to be sensitive to DNS lookup timeout when initiating an ODBC connection. A workaround is to provide the machine with the IP matching the OCDM FQDN by adding a *hosts* file record. The suitability of this workaround depends on the stability of the IP address - if it static then it should not need to be updated after being created once per machine.

The IP address and server names are stable so this should only need to be done once per user. The hosts file is usually in the following directory:

```
C:\Windows\System32\drivers\etc\hosts
```

- Run following command in an administrator command prompt to add the record to the end of the hosts file:

```
echo     myOCDM_IP    myOCDM_FQDN>> C:\Windows\System32\drivers\etc\hosts
```

### ODBC Connections
Most applications that can use ODBC will accept and ODBC string to define the connection parameters. FileDSNs can provide the same parameters, but have the advantage of being able to be centrally managed.

In the following examples, to use the 64bit driver, use the driver name "PostgreSQL Unicode(x64)"; for 32bit, use the driver name "PostgreSQL Unicode".

#### ODBC Connection Strings
ODBC connection strings use the following syntax (adjust each parameter as appropriate):

```
"DRIVER={PostgreSQL Unicode(x64)};DATABASE=openclinica_fdw_db;SERVER=myOCDM_FQDN;PORT=myOCDM_port;SSLmode=verify-full;TextAsLongVarchar=0;UseDeclareFetch=1"
```

#### ODBC FileDSNs
FileDSNs use the following syntax (adjust each parameter as appropriate):

- Create a file named *ocdm-x64.dsn* that contains the following text:

```
[ODBC]
DATABASE=openclinica_fdw_db
DRIVER=PostgreSQL Unicode(x64)
SERVER=myOCDM_FQDN
PORT=myOCDM_Port
SSLmode=verify-full
TextAsLongVarchar=0
UseDeclareFetch=1
```

- Do the same for the 32 bit driver, create a file named *ocdm-x86.dsn*, with the following difference:

```
DRIVER=PostgreSQL Unicode
```

- Use a reference to the appropriate FileDSN in ODBC connection string as follows:

```
"FILEDSN=\\path\to\ocdm-x64.dsn"
```

#### SAS ODBC Syntax
The following command creates an ODBC connection to OCDM with a creates a LIBREF to *myStudyName* (insert File DSN reference string, or ODBC connection string):

```sas
LIBNAME myStudyNameLibName ODBC SCHEMA=myStudyNameSchemaName
NOPROMPT="fileDSN reference string, or ODBC connection string";
RUN;
```

The *SCHEMA* instruction informs SAS that references to objects in that library refer to objects in the specified schema, so that only the view name needs to be specified when writing SET statements (as shown in the following example).

The created library may only show views in the myStudyNameSchemaName schema, but not materialized views. These can still be accessed by name, for example the following command copies the contents of the *subjects* materialized view to the *work* library:

```sas
DATA work.subjects; SET myStudyNameLibName.subjects; RUN;
```

#### Stata ODBC Syntax
The following command creates an ODBC connection to OCDM and copies the contents of the *subjects* materialized view for *myStudyName* (insert File DSN reference string, or ODBC connection string):

```stata
odbc load, table("myStudyNameSchemaName.subjects") noquote connectionstring("fileDSN reference string, or ODBC connection string")
```

#### Microsoft Office
MS Office ODBC connection strings require a prefix of "ODBC;". Generally, it is easier to create the connection by browsing to the FileDSN, particularly for MS Excel.

In MS Access, pass-through queries accept an ODBC connection string in the property sheet. Alternatively, select the fileDSN location and Access will insert the equivalent ODBC connection string for the pass-through query. Linked tables can also be created by selecting the fileDSN location.

When creating local queries based on pass-through queries and joining queries, performance can be very slow. For example a query that executes on the server in ~20ms can take ~20 seconds to run in Access. In this situation, execution time was improved to ~3 seconds by changing Access database settings. Close all database objects, then go to Access Options -> Current Database -> Name AutoCorrect Options. Ensure that all autocorrect options are unchecked (Track Name, Perform, Log name). Another useful setting to change (off by default) is underneath; Filter lookup options -> Show list of values in: ODBC fields.