# \[ package\_v5.4.11.0.tar.gz ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: package\_v5.4.11.0.tar.gz

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |    26 |
| HIGH     |    45 |
| MEDIUM   |    45 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/InterMax/InterMax_5.4/package_v5.4.11.0.tar_dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                                                                       | Version          | 취약점 수 | 최고 CVSS | CISA KEV                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------- | ---------------- | ----: | ------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [PlatformJS.jar >> tomcat-embed-core-9.0.68.jar](package_v5.4.11.0.tar_security-report.md#dep-ec95a312)                          | 9.0.68           |     7 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2025-24813">CVE-2025-24813</a><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [netty-all-4.1.26.Final.jar](package_v5.4.11.0.tar_security-report.md#dep-831e4c20)                                              | 4.1.26.Final     |     3 |  🟥 9.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [PlatformJS.jar >> netty-transport-4.1.84.Final.jar](package_v5.4.11.0.tar_security-report.md#dep-d03da164)                      | 4.1.84.Final     |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [PlatformJS.jar >> springfox-swagger-ui-2.6.1.jar >> jquery-1.8.0.min.js](package_v5.4.11.0.tar_security-report.md#dep-3f3ab1b3) | 1.8.0.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p>                                                                                 |
| [flink-core-1.11.0.jar](package_v5.4.11.0.tar_security-report.md#dep-24959856)                                                   | 1.11.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-17519">CVE-2020-17519</a></p>                                                                                 |
| [force-shading-1.11.0.jar](package_v5.4.11.0.tar_security-report.md#dep-86aa6580)                                                | 1.11.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-17519">CVE-2020-17519</a></p>                                                                                 |
| [grpc-api-1.51.0.jar](package_v5.4.11.0.tar_security-report.md#dep-baf531df)                                                     | 1.51.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [grpc-core-1.41.0.jar](package_v5.4.11.0.tar_security-report.md#dep-cf91f137)                                                    | 1.41.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [grpc-netty-shaded-1.41.0.jar](package_v5.4.11.0.tar_security-report.md#dep-b392bb33)                                            | 1.41.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [grpc-protobuf-1.51.0.jar](package_v5.4.11.0.tar_security-report.md#dep-61664401)                                                | 1.51.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [grpc-protobuf-lite-1.51.0.jar](package_v5.4.11.0.tar_security-report.md#dep-60724ebc)                                           | 1.51.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [grpc-stub-1.51.0.jar](package_v5.4.11.0.tar_security-report.md#dep-af07810a)                                                    | 1.51.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [ingester.jar >> netty-transport-4.1.87.Final.jar](package_v5.4.11.0.tar_security-report.md#dep-04aac2af)                        | 4.1.87.Final     |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [jetty-io-9.4.48.v20220622.jar](package_v5.4.11.0.tar_security-report.md#dep-d270d916)                                           | 9.4.48.v20220622 |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [jetty-server-9.4.48.v20220622.jar](package_v5.4.11.0.tar_security-report.md#dep-1e2cbd86)                                       | 9.4.48.v20220622 |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [jquery-1.10.2.js](package_v5.4.11.0.tar_security-report.md#dep-0fee0fd5)                                                        | 1.10.2           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p>                                                                                 |
| [jquery-1.7.min.js](package_v5.4.11.0.tar_security-report.md#dep-e9f846ef)                                                       | 1.7.min          |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p>                                                                                 |
| [jquery-2.1.3.min.js](package_v5.4.11.0.tar_security-report.md#dep-9e8c5aaa)                                                     | 2.1.3.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p>                                                                                 |
| [jquery-2.1.4.min.js](package_v5.4.11.0.tar_security-report.md#dep-583a663f)                                                     | 2.1.4.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p>                                                                                 |
| [jquery-2.2.4.min.js](package_v5.4.11.0.tar_security-report.md#dep-5df2017a)                                                     | 2.2.4.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p>                                                                                 |
| [jquery.min.js](package_v5.4.11.0.tar_security-report.md#dep-aa39a2dd)                                                           | 1.10.2           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p>                                                                                 |
| [jquery.min.js](package_v5.4.11.0.tar_security-report.md#dep-91a23ae9)                                                           | 1.8.2            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p>                                                                                 |
| [netty-transport-4.1.78.Final.jar](package_v5.4.11.0.tar_security-report.md#dep-dd824ad3)                                        | 4.1.78.Final     |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [netty-transport-4.1.89.Final.jar](package_v5.4.11.0.tar_security-report.md#dep-32419e75)                                        | 4.1.89.Final     |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [netty-transport-4.1.90.Final.jar](package_v5.4.11.0.tar_security-report.md#dep-21bd2c34)                                        | 4.1.90.Final     |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [netty-transport-udt-4.1.90.Final.jar](package_v5.4.11.0.tar_security-report.md#dep-086e213d)                                    | 4.1.90.Final     |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p>                                                                                 |
| [jackson-databind-2.8.6.jar](package_v5.4.11.0.tar_security-report.md#dep-c95a419d)                                              | 2.8.6            |    26 | 🟥 10.0 | -                                                                                                                                                                         |
| [jackson-databind-2.9.8.jar](package_v5.4.11.0.tar_security-report.md#dep-4eb93179)                                              | 2.9.8            |    14 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> springfox-swagger-ui-2.6.1.jar >> handlebars-4.0.5.js](package_v5.4.11.0.tar_security-report.md#dep-9d903929) | 4.0.5            |     3 |  🟥 9.8 | -                                                                                                                                                                         |
| [h2-1.4.200.jar](package_v5.4.11.0.tar_security-report.md#dep-6cfe5336)                                                          | 1.4.200          |     3 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> spring-security-core-5.7.4.jar](package_v5.4.11.0.tar_security-report.md#dep-2ad4be5e)                        | 5.7.4            |     2 |  🟥 9.8 | -                                                                                                                                                                         |
| [postgresql-9.4.1212.jre6.jar](package_v5.4.11.0.tar_security-report.md#dep-657468c1)                                            | 9.4.1212.jre6    |     2 |  🟥 9.8 | -                                                                                                                                                                         |
| [Chart.js](package_v5.4.11.0.tar_security-report.md#dep-964daa44)                                                                | 1.0.1-beta.4     |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [Chart.min.js](package_v5.4.11.0.tar_security-report.md#dep-3f11df54)                                                            | 1.0.1-beta.4     |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> commons-text-1.9.jar](package_v5.4.11.0.tar_security-report.md#dep-3c37e4b8)                                  | 1.9              |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> postgresql-42.3.7.jar](package_v5.4.11.0.tar_security-report.md#dep-3321fd60)                                 | 42.3.7           |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> snakeyaml-1.30.jar](package_v5.4.11.0.tar_security-report.md#dep-c5b5747a)                                    | 1.30             |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> spring-boot-2.7.5.jar](package_v5.4.11.0.tar_security-report.md#dep-fdbebdea)                                 | 2.7.5            |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> spring-boot-jarmode-layertools-2.7.5.jar](package_v5.4.11.0.tar_security-report.md#dep-8b233f2b)              | 2.7.5            |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> spring-web-5.3.23.jar](package_v5.4.11.0.tar_security-report.md#dep-d9ac0073)                                 | 5.3.23           |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [PlatformJS.jar >> xmlbeans-2.6.0.jar](package_v5.4.11.0.tar_security-report.md#dep-bcab889a)                                    | 2.6.0            |     1 |  🟥 9.1 | -                                                                                                                                                                         |
| [flink-shaded-zookeeper-3-3.4.14-11.0.jar](package_v5.4.11.0.tar_security-report.md#dep-687d6cc6)                                | 3.4.14-11.0      |     1 |  🟥 9.1 | -                                                                                                                                                                         |
| [ingester.jar >> postgresql-42.3.8.jar](package_v5.4.11.0.tar_security-report.md#dep-1aa3f9d5)                                   | 42.3.8           |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [ingester.jar >> spring-boot-2.7.8.jar](package_v5.4.11.0.tar_security-report.md#dep-3d8197af)                                   | 2.7.8            |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [ingester.jar >> spring-boot-jarmode-layertools-2.7.8.jar](package_v5.4.11.0.tar_security-report.md#dep-051dd55c)                | 2.7.8            |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [lodash.js](package_v5.4.11.0.tar_security-report.md#dep-6f67c617)                                                               | 1.0.1            |     1 |  🟥 9.1 | -                                                                                                                                                                         |
| [postgresql-42.5.1.jar](package_v5.4.11.0.tar_security-report.md#dep-c1844a51)                                                   | 42.5.1           |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [scala-library-2.13.8.jar](package_v5.4.11.0.tar_security-report.md#dep-cce99e97)                                                | 2.13.8           |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [snakeyaml-1.21.jar](package_v5.4.11.0.tar_security-report.md#dep-314b715d)                                                      | 1.21             |     1 |  🟥 9.8 | -                                                                                                                                                                         |
| [zookeeper-3.6.3.jar](package_v5.4.11.0.tar_security-report.md#dep-ab0790fb)                                                     | 3.6.3            |     1 |  🟥 9.1 | -                                                                                                                                                                         |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### jackson-databind-2.8.6.jar <a href="#dep-c95a419d" id="dep-c95a419d"></a>

* **Version:** 2.8.6
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/pootprinter/lib/jackson-databind-2.8.6.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (26)</summary>

* [CVE-2018-14721](https://nvd.nist.gov/vuln/detail/CVE-2018-14721) \[CRITICAL] (🟥 10.0) - [CWE-918](https://cwe.mitre.org/data/definitions/918.html)
* [CVE-2017-15095](https://nvd.nist.gov/vuln/detail/CVE-2017-15095) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2017-17485](https://nvd.nist.gov/vuln/detail/CVE-2017-17485) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2017-7525](https://nvd.nist.gov/vuln/detail/CVE-2017-7525) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-11307](https://nvd.nist.gov/vuln/detail/CVE-2018-11307) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-14718](https://nvd.nist.gov/vuln/detail/CVE-2018-14718) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-14719](https://nvd.nist.gov/vuln/detail/CVE-2018-14719) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-14720](https://nvd.nist.gov/vuln/detail/CVE-2018-14720) \[CRITICAL] (🟥 9.8) - [CWE-611](https://cwe.mitre.org/data/definitions/611.html)
* [CVE-2018-19360](https://nvd.nist.gov/vuln/detail/CVE-2018-19360) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-19361](https://nvd.nist.gov/vuln/detail/CVE-2018-19361) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-19362](https://nvd.nist.gov/vuln/detail/CVE-2018-19362) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-7489](https://nvd.nist.gov/vuln/detail/CVE-2018-7489) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-14379](https://nvd.nist.gov/vuln/detail/CVE-2019-14379) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)
* [CVE-2019-14540](https://nvd.nist.gov/vuln/detail/CVE-2019-14540) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-14892](https://nvd.nist.gov/vuln/detail/CVE-2019-14892) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-14893](https://nvd.nist.gov/vuln/detail/CVE-2019-14893) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16335](https://nvd.nist.gov/vuln/detail/CVE-2019-16335) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16942](https://nvd.nist.gov/vuln/detail/CVE-2019-16942) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16943](https://nvd.nist.gov/vuln/detail/CVE-2019-16943) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-17267](https://nvd.nist.gov/vuln/detail/CVE-2019-17267) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-17531](https://nvd.nist.gov/vuln/detail/CVE-2019-17531) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-20330](https://nvd.nist.gov/vuln/detail/CVE-2019-20330) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-8840](https://nvd.nist.gov/vuln/detail/CVE-2020-8840) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-9546](https://nvd.nist.gov/vuln/detail/CVE-2020-9546) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-9547](https://nvd.nist.gov/vuln/detail/CVE-2020-9547) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-9548](https://nvd.nist.gov/vuln/detail/CVE-2020-9548) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)

</details>

#### jackson-databind-2.9.8.jar <a href="#dep-4eb93179" id="dep-4eb93179"></a>

* **Version:** 2.9.8
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_M/lib/jackson-databind-2.9.8.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (14)</summary>

* [CVE-2019-14379](https://nvd.nist.gov/vuln/detail/CVE-2019-14379) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)
* [CVE-2019-14540](https://nvd.nist.gov/vuln/detail/CVE-2019-14540) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-14892](https://nvd.nist.gov/vuln/detail/CVE-2019-14892) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-14893](https://nvd.nist.gov/vuln/detail/CVE-2019-14893) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16335](https://nvd.nist.gov/vuln/detail/CVE-2019-16335) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16942](https://nvd.nist.gov/vuln/detail/CVE-2019-16942) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16943](https://nvd.nist.gov/vuln/detail/CVE-2019-16943) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-17267](https://nvd.nist.gov/vuln/detail/CVE-2019-17267) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-17531](https://nvd.nist.gov/vuln/detail/CVE-2019-17531) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-20330](https://nvd.nist.gov/vuln/detail/CVE-2019-20330) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-8840](https://nvd.nist.gov/vuln/detail/CVE-2020-8840) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-9546](https://nvd.nist.gov/vuln/detail/CVE-2020-9546) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-9547](https://nvd.nist.gov/vuln/detail/CVE-2020-9547) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-9548](https://nvd.nist.gov/vuln/detail/CVE-2020-9548) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)

</details>

#### PlatformJS.jar >> tomcat-embed-core-9.0.68.jar <a href="#dep-ec95a312" id="dep-ec95a312"></a>

* **Version:** 9.0.68
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/tomcat-embed-core-9.0.68.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (7)</summary>

* [CVE-2024-50379](https://nvd.nist.gov/vuln/detail/CVE-2024-50379) \[CRITICAL] (🟥 9.8) - [CWE-367](https://cwe.mitre.org/data/definitions/367.html)
* [CVE-2024-52316](https://nvd.nist.gov/vuln/detail/CVE-2024-52316) \[CRITICAL] (🟥 9.8) - [CWE-754](https://cwe.mitre.org/data/definitions/754.html)
* [CVE-2024-56337](https://nvd.nist.gov/vuln/detail/CVE-2024-56337) \[CRITICAL] (🟥 9.8) - [CWE-367](https://cwe.mitre.org/data/definitions/367.html)
* [CVE-2025-31651](https://nvd.nist.gov/vuln/detail/CVE-2025-31651) \[CRITICAL] (🟥 9.8) - [CWE-116](https://cwe.mitre.org/data/definitions/116.html)
* [CVE-2025-55754](https://nvd.nist.gov/vuln/detail/CVE-2025-55754) \[CRITICAL] (🟥 9.6) - [CWE-150](https://cwe.mitre.org/data/definitions/150.html)
* [CVE-2025-24813](https://nvd.nist.gov/vuln/detail/CVE-2025-24813) \[CRITICAL] (🟥 9.8) - [CWE-44](https://cwe.mitre.org/data/definitions/44.html)\
  🔴 **CISA Known Exploited** (Due: 2025-04-22)
  * **CISA 정보:**
    * Product: Tomcat
    * Name: Apache Tomcat Path Equivalence Vulnerability
    * Date Added: 2025-04-01
    * Due Date: 2025-04-22
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: Apache Tomcat contains a path equivalence vulnerability that allows a remote attacker to execute code, disclose information, or inject malicious content via a partial PUT request.
* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### PlatformJS.jar >> springfox-swagger-ui-2.6.1.jar >> handlebars-4.0.5.js <a href="#dep-9d903929" id="dep-9d903929"></a>

* **Version:** 4.0.5
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/springfox-swagger-ui-2.6.1.jar/META-INF/resources/webjars/springfox-swagger-ui/lib/handlebars-4.0.5.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2019-19919](https://nvd.nist.gov/vuln/detail/CVE-2019-19919) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)
* [CVE-2021-23369](https://nvd.nist.gov/vuln/detail/CVE-2021-23369) \[CRITICAL] (🟥 9.8) - NVD-CWE-noinfo
* [CVE-2021-23383](https://nvd.nist.gov/vuln/detail/CVE-2021-23383) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### h2-1.4.200.jar <a href="#dep-6cfe5336" id="dep-6cfe5336"></a>

* **Version:** 1.4.200
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/pootprinter/lib/h2-1.4.200.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2021-42392](https://nvd.nist.gov/vuln/detail/CVE-2021-42392) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2022-23221](https://nvd.nist.gov/vuln/detail/CVE-2022-23221) \[CRITICAL] (🟥 9.8) - [CWE-88](https://cwe.mitre.org/data/definitions/88.html)
* [CVE-2021-23463](https://nvd.nist.gov/vuln/detail/CVE-2021-23463) \[CRITICAL] (🟥 9.1) - [CWE-611](https://cwe.mitre.org/data/definitions/611.html)

</details>

#### netty-all-4.1.26.Final.jar <a href="#dep-831e4c20" id="dep-831e4c20"></a>

* **Version:** 4.1.26.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/pootprinter/lib/netty-all-4.1.26.Final.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2019-20444](https://nvd.nist.gov/vuln/detail/CVE-2019-20444) \[CRITICAL] (🟥 9.1) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2019-20445](https://nvd.nist.gov/vuln/detail/CVE-2019-20445) \[CRITICAL] (🟥 9.1) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### PlatformJS.jar >> spring-security-core-5.7.4.jar <a href="#dep-2ad4be5e" id="dep-2ad4be5e"></a>

* **Version:** 5.7.4
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/spring-security-core-5.7.4.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2022-31692](https://nvd.nist.gov/vuln/detail/CVE-2022-31692) \[CRITICAL] (🟥 9.8) - [CWE-639](https://cwe.mitre.org/data/definitions/639.html)
* [CVE-2023-34034](https://nvd.nist.gov/vuln/detail/CVE-2023-34034) \[CRITICAL] (🟥 9.8) - [CWE-281](https://cwe.mitre.org/data/definitions/281.html)

</details>

#### postgresql-9.4.1212.jre6.jar <a href="#dep-657468c1" id="dep-657468c1"></a>

* **Version:** 9.4.1212.jre6
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_M/lib/postgresql-9.4.1212.jre6.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2022-21724](https://nvd.nist.gov/vuln/detail/CVE-2022-21724) \[CRITICAL] (🟥 9.8) - [CWE-665](https://cwe.mitre.org/data/definitions/665.html)
* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### Chart.js <a href="#dep-964daa44" id="dep-964daa44"></a>

* **Version:** 1.0.1-beta.4
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/chart.js-master/Chart.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-7746](https://nvd.nist.gov/vuln/detail/CVE-2020-7746) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### Chart.min.js <a href="#dep-3f11df54" id="dep-3f11df54"></a>

* **Version:** 1.0.1-beta.4
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/chart.js-master/Chart.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-7746](https://nvd.nist.gov/vuln/detail/CVE-2020-7746) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### PlatformJS.jar >> commons-text-1.9.jar <a href="#dep-3c37e4b8" id="dep-3c37e4b8"></a>

* **Version:** 1.9
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/commons-text-1.9.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2022-42889](https://nvd.nist.gov/vuln/detail/CVE-2022-42889) \[CRITICAL] (🟥 9.8) - [CWE-94](https://cwe.mitre.org/data/definitions/94.html)

</details>

#### PlatformJS.jar >> netty-transport-4.1.84.Final.jar <a href="#dep-d03da164" id="dep-d03da164"></a>

* **Version:** 4.1.84.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/netty-transport-4.1.84.Final.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### PlatformJS.jar >> postgresql-42.3.7.jar <a href="#dep-3321fd60" id="dep-3321fd60"></a>

* **Version:** 42.3.7
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/postgresql-42.3.7.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### PlatformJS.jar >> snakeyaml-1.30.jar <a href="#dep-c5b5747a" id="dep-c5b5747a"></a>

* **Version:** 1.30
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/snakeyaml-1.30.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2022-1471](https://nvd.nist.gov/vuln/detail/CVE-2022-1471) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)

</details>

#### PlatformJS.jar >> spring-boot-2.7.5.jar <a href="#dep-fdbebdea" id="dep-fdbebdea"></a>

* **Version:** 2.7.5
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/spring-boot-2.7.5.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-20873](https://nvd.nist.gov/vuln/detail/CVE-2023-20873) \[CRITICAL] (🟥 9.8) - NVD-CWE-noinfo

</details>

#### PlatformJS.jar >> spring-boot-jarmode-layertools-2.7.5.jar <a href="#dep-8b233f2b" id="dep-8b233f2b"></a>

* **Version:** 2.7.5
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/spring-boot-jarmode-layertools-2.7.5.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-20873](https://nvd.nist.gov/vuln/detail/CVE-2023-20873) \[CRITICAL] (🟥 9.8) - NVD-CWE-noinfo

</details>

#### PlatformJS.jar >> spring-web-5.3.23.jar <a href="#dep-d9ac0073" id="dep-d9ac0073"></a>

* **Version:** 5.3.23
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/spring-web-5.3.23.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2016-1000027](https://nvd.nist.gov/vuln/detail/CVE-2016-1000027) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)

</details>

#### PlatformJS.jar >> springfox-swagger-ui-2.6.1.jar >> jquery-1.8.0.min.js <a href="#dep-3f3ab1b3" id="dep-3f3ab1b3"></a>

* **Version:** 1.8.0.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/springfox-swagger-ui-2.6.1.jar/META-INF/resources/webjars/springfox-swagger-ui/lib/jquery-1.8.0.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023) \[MEDIUM] (6.1) - [CWE-79](https://cwe.mitre.org/data/definitions/79.html)\
  🔴 **CISA Known Exploited** (Due: 2025-02-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: JQuery
    * Name: JQuery Cross-Site Scripting (XSS) Vulnerability
    * Date Added: 2025-01-23
    * Due Date: 2025-02-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: JQuery contains a persistent cross-site scripting (XSS) vulnerability. When passing maliciously formed, untrusted input enclosed in HTML tags, JQuery's DOM manipulators can execute untrusted code in the context of the user's browser.

</details>

#### PlatformJS.jar >> xmlbeans-2.6.0.jar <a href="#dep-bcab889a" id="dep-bcab889a"></a>

* **Version:** 2.6.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/bin/PlatformJS.jar/BOOT-INF/lib/xmlbeans-2.6.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-23926](https://nvd.nist.gov/vuln/detail/CVE-2021-23926) \[CRITICAL] (🟥 9.1) - [CWE-776](https://cwe.mitre.org/data/definitions/776.html)

</details>

#### flink-core-1.11.0.jar <a href="#dep-24959856" id="dep-24959856"></a>

* **Version:** 1.11.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/pootprinter/lib/flink-core-1.11.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-17519](https://nvd.nist.gov/vuln/detail/CVE-2020-17519) \[HIGH] (🟧 7.5) - [CWE-552](https://cwe.mitre.org/data/definitions/552.html)\
  🔴 **CISA Known Exploited** (Due: 2024-06-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: Flink
    * Name: Apache Flink Improper Access Control Vulnerability
    * Date Added: 2024-05-23
    * Due Date: 2024-06-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: Apache Flink contains an improper access control vulnerability that allows an attacker to read any file on the local filesystem of the JobManager through its REST interface.

</details>

#### flink-shaded-zookeeper-3-3.4.14-11.0.jar <a href="#dep-687d6cc6" id="dep-687d6cc6"></a>

* **Version:** 3.4.14-11.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/pootprinter/lib/flink-shaded-zookeeper-3-3.4.14-11.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44981](https://nvd.nist.gov/vuln/detail/CVE-2023-44981) \[CRITICAL] (🟥 9.1) - [CWE-639](https://cwe.mitre.org/data/definitions/639.html)

</details>

#### force-shading-1.11.0.jar <a href="#dep-86aa6580" id="dep-86aa6580"></a>

* **Version:** 1.11.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/pootprinter/lib/force-shading-1.11.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-17519](https://nvd.nist.gov/vuln/detail/CVE-2020-17519) \[HIGH] (🟧 7.5) - [CWE-552](https://cwe.mitre.org/data/definitions/552.html)\
  🔴 **CISA Known Exploited** (Due: 2024-06-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: Flink
    * Name: Apache Flink Improper Access Control Vulnerability
    * Date Added: 2024-05-23
    * Due Date: 2024-06-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: Apache Flink contains an improper access control vulnerability that allows an attacker to read any file on the local filesystem of the JobManager through its REST interface.

</details>

#### grpc-api-1.51.0.jar <a href="#dep-baf531df" id="dep-baf531df"></a>

* **Version:** 1.51.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_M/lib/grpc-api-1.51.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### grpc-core-1.41.0.jar <a href="#dep-cf91f137" id="dep-cf91f137"></a>

* **Version:** 1.41.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_M/lib/grpc-core-1.41.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### grpc-netty-shaded-1.41.0.jar <a href="#dep-b392bb33" id="dep-b392bb33"></a>

* **Version:** 1.41.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_S1/lib/grpc-netty-shaded-1.41.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### grpc-protobuf-1.51.0.jar <a href="#dep-61664401" id="dep-61664401"></a>

* **Version:** 1.51.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_M/lib/grpc-protobuf-1.51.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### grpc-protobuf-lite-1.51.0.jar <a href="#dep-60724ebc" id="dep-60724ebc"></a>

* **Version:** 1.51.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_S1/lib/grpc-protobuf-lite-1.51.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### grpc-stub-1.51.0.jar <a href="#dep-af07810a" id="dep-af07810a"></a>

* **Version:** 1.51.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_S1/lib/grpc-stub-1.51.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### ingester.jar >> netty-transport-4.1.87.Final.jar <a href="#dep-04aac2af" id="dep-04aac2af"></a>

* **Version:** 4.1.87.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/ingester/bin/ingester.jar/BOOT-INF/lib/netty-transport-4.1.87.Final.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### ingester.jar >> postgresql-42.3.8.jar <a href="#dep-1aa3f9d5" id="dep-1aa3f9d5"></a>

* **Version:** 42.3.8
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/ingester/bin/ingester.jar/BOOT-INF/lib/postgresql-42.3.8.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### ingester.jar >> spring-boot-2.7.8.jar <a href="#dep-3d8197af" id="dep-3d8197af"></a>

* **Version:** 2.7.8
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/ingester/bin/ingester.jar/BOOT-INF/lib/spring-boot-2.7.8.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-20873](https://nvd.nist.gov/vuln/detail/CVE-2023-20873) \[CRITICAL] (🟥 9.8) - NVD-CWE-noinfo

</details>

#### ingester.jar >> spring-boot-jarmode-layertools-2.7.8.jar <a href="#dep-051dd55c" id="dep-051dd55c"></a>

* **Version:** 2.7.8
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/ingester/bin/ingester.jar/BOOT-INF/lib/spring-boot-jarmode-layertools-2.7.8.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-20873](https://nvd.nist.gov/vuln/detail/CVE-2023-20873) \[CRITICAL] (🟥 9.8) - NVD-CWE-noinfo

</details>

#### jetty-io-9.4.48.v20220622.jar <a href="#dep-d270d916" id="dep-d270d916"></a>

* **Version:** 9.4.48.v20220622
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/kafka/libs/jetty-io-9.4.48.v20220622.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### jetty-server-9.4.48.v20220622.jar <a href="#dep-1e2cbd86" id="dep-1e2cbd86"></a>

* **Version:** 9.4.48.v20220622
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/kafka/libs/jetty-server-9.4.48.v20220622.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### jquery-1.10.2.js <a href="#dep-0fee0fd5" id="dep-0fee0fd5"></a>

* **Version:** 1.10.2
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/handsontable/lib/jquery-1.10.2.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023) \[MEDIUM] (6.1) - [CWE-79](https://cwe.mitre.org/data/definitions/79.html)\
  🔴 **CISA Known Exploited** (Due: 2025-02-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: JQuery
    * Name: JQuery Cross-Site Scripting (XSS) Vulnerability
    * Date Added: 2025-01-23
    * Due Date: 2025-02-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: JQuery contains a persistent cross-site scripting (XSS) vulnerability. When passing maliciously formed, untrusted input enclosed in HTML tags, JQuery's DOM manipulators can execute untrusted code in the context of the user's browser.

</details>

#### jquery-1.7.min.js <a href="#dep-e9f846ef" id="dep-e9f846ef"></a>

* **Version:** 1.7.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/jquery-1.7.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023) \[MEDIUM] (6.1) - [CWE-79](https://cwe.mitre.org/data/definitions/79.html)\
  🔴 **CISA Known Exploited** (Due: 2025-02-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: JQuery
    * Name: JQuery Cross-Site Scripting (XSS) Vulnerability
    * Date Added: 2025-01-23
    * Due Date: 2025-02-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: JQuery contains a persistent cross-site scripting (XSS) vulnerability. When passing maliciously formed, untrusted input enclosed in HTML tags, JQuery's DOM manipulators can execute untrusted code in the context of the user's browser.

</details>

#### jquery-2.1.3.min.js <a href="#dep-9e8c5aaa" id="dep-9e8c5aaa"></a>

* **Version:** 2.1.3.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/jquery-2.1.3.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023) \[MEDIUM] (6.1) - [CWE-79](https://cwe.mitre.org/data/definitions/79.html)\
  🔴 **CISA Known Exploited** (Due: 2025-02-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: JQuery
    * Name: JQuery Cross-Site Scripting (XSS) Vulnerability
    * Date Added: 2025-01-23
    * Due Date: 2025-02-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: JQuery contains a persistent cross-site scripting (XSS) vulnerability. When passing maliciously formed, untrusted input enclosed in HTML tags, JQuery's DOM manipulators can execute untrusted code in the context of the user's browser.

</details>

#### jquery-2.1.4.min.js <a href="#dep-583a663f" id="dep-583a663f"></a>

* **Version:** 2.1.4.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/jquery-2.1.4.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023) \[MEDIUM] (6.1) - [CWE-79](https://cwe.mitre.org/data/definitions/79.html)\
  🔴 **CISA Known Exploited** (Due: 2025-02-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: JQuery
    * Name: JQuery Cross-Site Scripting (XSS) Vulnerability
    * Date Added: 2025-01-23
    * Due Date: 2025-02-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: JQuery contains a persistent cross-site scripting (XSS) vulnerability. When passing maliciously formed, untrusted input enclosed in HTML tags, JQuery's DOM manipulators can execute untrusted code in the context of the user's browser.

</details>

#### jquery-2.2.4.min.js <a href="#dep-5df2017a" id="dep-5df2017a"></a>

* **Version:** 2.2.4.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/jquery-2.2.4.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023) \[MEDIUM] (6.1) - [CWE-79](https://cwe.mitre.org/data/definitions/79.html)\
  🔴 **CISA Known Exploited** (Due: 2025-02-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: JQuery
    * Name: JQuery Cross-Site Scripting (XSS) Vulnerability
    * Date Added: 2025-01-23
    * Due Date: 2025-02-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: JQuery contains a persistent cross-site scripting (XSS) vulnerability. When passing maliciously formed, untrusted input enclosed in HTML tags, JQuery's DOM manipulators can execute untrusted code in the context of the user's browser.

</details>

#### jquery.min.js <a href="#dep-aa39a2dd" id="dep-aa39a2dd"></a>

* **Version:** 1.10.2
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/handsontable/lib/jquery.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023) \[MEDIUM] (6.1) - [CWE-79](https://cwe.mitre.org/data/definitions/79.html)\
  🔴 **CISA Known Exploited** (Due: 2025-02-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: JQuery
    * Name: JQuery Cross-Site Scripting (XSS) Vulnerability
    * Date Added: 2025-01-23
    * Due Date: 2025-02-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: JQuery contains a persistent cross-site scripting (XSS) vulnerability. When passing maliciously formed, untrusted input enclosed in HTML tags, JQuery's DOM manipulators can execute untrusted code in the context of the user's browser.

</details>

#### jquery.min.js <a href="#dep-91a23ae9" id="dep-91a23ae9"></a>

* **Version:** 1.8.2
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/handsontable/src/3rdparty/walkontable/test/jasmine/lib/jquery.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-11023](https://nvd.nist.gov/vuln/detail/CVE-2020-11023) \[MEDIUM] (6.1) - [CWE-79](https://cwe.mitre.org/data/definitions/79.html)\
  🔴 **CISA Known Exploited** (Due: 2025-02-13) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: JQuery
    * Name: JQuery Cross-Site Scripting (XSS) Vulnerability
    * Date Added: 2025-01-23
    * Due Date: 2025-02-13
    * Required Action: Apply mitigations per vendor instructions or discontinue use of the product if mitigations are unavailable.
    * Description: JQuery contains a persistent cross-site scripting (XSS) vulnerability. When passing maliciously formed, untrusted input enclosed in HTML tags, JQuery's DOM manipulators can execute untrusted code in the context of the user's browser.

</details>

#### lodash.js <a href="#dep-6f67c617" id="dep-6f67c617"></a>

* **Version:** 1.0.1
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/PlatformJS/intermax/lib/handsontable/test/performance/lib/benchmark.js/lodash.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2019-10744](https://nvd.nist.gov/vuln/detail/CVE-2019-10744) \[CRITICAL] (🟥 9.1) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### netty-transport-4.1.78.Final.jar <a href="#dep-dd824ad3" id="dep-dd824ad3"></a>

* **Version:** 4.1.78.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/kafka/libs/netty-transport-4.1.78.Final.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### netty-transport-4.1.89.Final.jar <a href="#dep-32419e75" id="dep-32419e75"></a>

* **Version:** 4.1.89.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/pootprinter/lib/netty-transport-4.1.89.Final.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### netty-transport-4.1.90.Final.jar <a href="#dep-21bd2c34" id="dep-21bd2c34"></a>

* **Version:** 4.1.90.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_M/lib/netty-transport-4.1.90.Final.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### netty-transport-udt-4.1.90.Final.jar <a href="#dep-086e213d" id="dep-086e213d"></a>

* **Version:** 4.1.90.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_S1/lib/netty-transport-udt-4.1.90.Final.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44487](https://nvd.nist.gov/vuln/detail/CVE-2023-44487) \[HIGH] (🟧 7.5) - [CWE-400](https://cwe.mitre.org/data/definitions/400.html)\
  🔴 **CISA Known Exploited** (Due: 2023-10-31) ⚠️ **확인 필요**
  * **CISA 정보:**
    * Product: HTTP/2
    * Name: HTTP/2 Rapid Reset Attack Vulnerability
    * Date Added: 2023-10-10
    * Due Date: 2023-10-31
    * Required Action: Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
    * Description: HTTP/2 contains a rapid reset vulnerability that allows for a distributed denial-of-service attack (DDoS).

</details>

#### postgresql-42.5.1.jar <a href="#dep-c1844a51" id="dep-c1844a51"></a>

* **Version:** 42.5.1
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_M/lib/postgresql-42.5.1.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### scala-library-2.13.8.jar <a href="#dep-cce99e97" id="dep-cce99e97"></a>

* **Version:** 2.13.8
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/kafka/libs/scala-library-2.13.8.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2022-36944](https://nvd.nist.gov/vuln/detail/CVE-2022-36944) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)

</details>

#### snakeyaml-1.21.jar <a href="#dep-314b715d" id="dep-314b715d"></a>

* **Version:** 1.21
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/DGServer_M/lib/snakeyaml-1.21.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2022-1471](https://nvd.nist.gov/vuln/detail/CVE-2022-1471) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)

</details>

#### zookeeper-3.6.3.jar <a href="#dep-ab0790fb" id="dep-ab0790fb"></a>

* **Version:** 3.6.3
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.4/package_v5.4.11.0.tar.gz/package_v5.4.11.0.tar/InterMax5.4/kafka/libs/zookeeper-3.6.3.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44981](https://nvd.nist.gov/vuln/detail/CVE-2023-44981) \[CRITICAL] (🟥 9.1) - [CWE-639](https://cwe.mitre.org/data/definitions/639.html)

</details>
