# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an IBM i (AS400/iSeries) learning project targeting the PUB400.com public system (user: AKALEKAR1). It contains three subsystems:

1. **Node.js Customer Data Viewer** — Express web app connecting to IBM i via Mapepire
2. **Student Management System** — Full IBM i green-screen app using ILE architecture (RPGLE, SQLRPGLE, CLLE, DDS, COBOL)
3. **COBOL Calculator** — ILE service program demonstrating module binding

## Commands

### Node.js Web App
```bash
npm install   # Install Express + @ibm/mapepire-js
npm start     # Start server at http://localhost:3000
```

### IBM i Compilation (run on IBM i system via QCMD or SSH)
```
CALL AKALEKAR1/COMPILE      # Master build: creates source files, compiles all components
CALL AKALEKAR1/BUILDCALC    # Build calculator service program only
```

Individual compile commands used inside build scripts:
- `CRTDSPF` — display files (DDS screens)
- `CRTRPGMOD` / `CRTSQLRPGLE` — RPGLE/SQL modules
- `CRTSRVPGM` — bind modules into service program
- `CRTCLPGM` — compile CL programs
- `CRTSQLCBL` — COBOL with embedded SQL

### Python Tools
```bash
python print_customers.py --dsn IBMI --user AKALEKAR1 --password <pwd> --table akalekar1/customer
python Test.py
```

## Architecture

### Node.js App (`server.js`)
Single-file Express app. GET `/` connects to IBM i via a Mapepire connection pool, runs `SELECT` against `akalekar1/customer`, and returns server-rendered HTML. Port 3000.

### Student Management System (ILE layered architecture)

```
clle/menu.clle          ← Entry point (CALL AKALEKAR1/STRTMENU)
    └── dspf/menu.dspf  ← Green-screen main menu (4 options)
         ├── rpgle/studmaint.rpgle    ← Student maintenance program
         ├── cbl/COURMNT.cbl         ← Course maintenance (COBOL)
         ├── cbl/ENRMNT.cbl          ← Enrollment management (COBOL)
         └── clle/studreports.clle   ← Reports
              └── prtf/*.prtf        ← Printer file formats

Service Programs (bound via ile/binder_src.bnd):
  sqlrpgle/data_access.sqlrpgle  ← CRUD procedures (AddStudent, UpdateStudent, etc.)
  rpgle/business_logic.rpgle     ← Validation (ValidateStudentID, ValidateGrade, etc.)
```

Database schema is in `sql/student_schema.sql`: three tables — `STUDENTS`, `COURSES`, `ENROLLMENTS` in library `AKALEKAR1`.

### COBOL Calculator Service Program

```
cbl/CALCADD.cblle, CALCSUB.cblle, CALCMUL.cblle, CALCDIV.cblle
    ↓ CRTCBLMOD (creates modules)
ile/CALCSRV.bnd
    ↓ CRTSRVPGM → AKALEKAR1/CALCSRVPGM
```

Each COBOL module uses linkage section parameters: `LS-NUM1`, `LS-NUM2`, `LS-RESULT`.

## Key Conventions

- **Library**: All IBM i objects compile into library `AKALEKAR1`
- **Source files on IBM i**: QDDSSRC (display/printer DDS), QCBLSRC (COBOL), QCLLESRC (CL), QRPGLESRC (RPGLE), QSQLRPGLESRC (SQLRPGLE)
- **IFS path for sources**: `/home/AKALEKAR1/` (COMPILE.clle copies from IFS to source members before compiling)
- **Display files**: 24×80 green-screen format, F3=Exit, F12=Cancel conventions
- **Mapepire**: Used instead of `ibm_db` for Node.js IBM i connectivity; requires a running Mapepire server on the IBM i host
