# \[ 2506R\_DG.zip ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: 2506R\_DG.zip

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |     1 |
| HIGH     |     1 |
| MEDIUM   |     1 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/MFO/5.5.1/2506R_DG_dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                | Version | 취약점 수 | 최고 CVSS | CISA KEV |
| ------------------------------------------------------------------------- | ------- | ----: | ------: | -------- |
| [DGServer.jar (shaded: quartz)](2506r_dg_security-report.md#dep-43dd8efd) | 2.3.2   |     1 |  🟥 9.8 | -        |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### DGServer.jar (shaded: quartz) <a href="#dep-43dd8efd" id="dep-43dd8efd"></a>

* **Version:** 2.3.2
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.1/2506R_DG.zip/DGServer_M/bin/DGServer.jar/META-INF/maven/org.quartz-scheduler/quartz/pom.xml`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-39017](https://nvd.nist.gov/vuln/detail/CVE-2023-39017) \[CRITICAL] (🟥 9.8) - [CWE-94](https://cwe.mitre.org/data/definitions/94.html)

</details>
