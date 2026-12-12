# Modernization Plan: Java 25 and Spring Framework 7 Upgrade

**Project**: Fuzzy Services

---

## Technical Framework

- **Language**: Java; Maven compiler source/target currently 1.8
- **Framework**: Spring Core 3.0.5.RELEASE in the Spring module
- **Build Tool**: Maven multi-module project
- **Database**: None identified in the project configuration reviewed
- **Key Dependencies**: Spring Core 3.0.5.RELEASE, JUnit 4.8.2

## Overview

This modernization addresses the assessment finding that the project's Java
version has reached end of support. The project will move from Java 8 to Java
25 and update its Spring support to Spring Framework 7.x, as requested. The
multi-module project should continue to build and preserve its existing
behavior. A dependency CVE review and remediation will follow the upgrade.

No Azure service migration, infrastructure provisioning, or deployment is
included in this plan.

## Migration Impact Summary

| Application | Original technology | Target technology | Azure service | Comments |
|---|---|---|---|---|
| Fuzzy Services | Java 8; Spring Core 3.0.5 | Java 25; Spring Framework 7.x | None | Addresses the Java end-of-support assessment issue |

## Open Questions & Questionnaire

- [x] Q: What Java version should be the target? → A: Java 25
- [x] Q: Should the Spring module also be upgraded for compatibility?
  → A: Yes, upgrade to Spring Framework 7.x
- [x] Q: Should the plan provision infrastructure? → A: No; code modernization
  only, based on the selected assessment scope
- [x] Q: Should separate integration testing be added? → A: No; retain build
  and unit-test verification as upgrade success criteria
- [x] Q: Should dependency CVE remediation be included? → A: Yes
- [x] Q: Should the plan include Azure deployment? → A: No; deployment was
  outside the selected Java-upgrade scope
