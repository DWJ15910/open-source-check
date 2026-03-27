# \[ mfs\_v5.0.241230.install.linux\_x86\_64.tgz ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: mfs\_v5.0.241230.install.linux\_x86\_64.tgz

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |    21 |
| HIGH     |    12 |
| MEDIUM   |    11 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/MFS/241230/mfs_v5.0.241230.install.linux_x86_64_dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                                                                                                              | Version         | 취약점 수 | 최고 CVSS | CISA KEV                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ----: | ------: | ----------------------------------------------------------------------------------------- |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-infinispan-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-aee47a76)             | 9.4.6.v20170531 |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> cdi-core-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-40d538d7)                     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> fcgi-server-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-db193558)                  | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> http2-common-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-f6dba558)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> http2-server-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-355ddf75)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> javax-websocket-server-impl-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-1dce50ad)  | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-io-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-c123da23)                     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-memcached-sessions-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-756ac004)     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-server-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-d2cb49a8)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-spring-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-a8cb05cf)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-63450ea8) | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> start.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-abacd9e4)                                        | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> websocket-server-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-48c18109)             | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> websocket-servlet-9.4.6.v20170531.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-3570cb2b)            | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> spring-core-3.0.2.RELEASE.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-a0df57de)                    | 3.0.2.RELEASE   |     2 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2022-22965">CVE-2022-22965</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jquery.js](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-6bfdbe6f)                                        | 2.0.3           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jquery.min.js](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-83221a05)                                    | 2.0.3           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jackson-databind-2.8.9.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-9303ad21)                       | 2.8.9           |    25 | 🟥 10.0 | -                                                                                         |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> postgresql-42.2.5.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-a58dd4ec)                            | 42.2.5          |     2 |  🟥 9.8 | -                                                                                         |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> commons-fileupload-1.3.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-e39a155e)                       | 1.3             |     1 |  🟥 9.8 | -                                                                                         |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> dom4j-1.6.1.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-600bac77)                                  | 1.6.1           |     1 |  🟥 9.8 | -                                                                                         |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> lodash.min.js](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-f84b0258)                                    | 1.3.1           |     1 |  🟥 9.1 | -                                                                                         |
| [mfs\_v5.0.241230.install.linux\_x86\_64.tar >> xmlbeans-2.3.0.jar](mfs_v5.0.241230.install.linux_x86_64_security-report.md#dep-bf4e2cab)                               | 2.3.0           |     1 |  🟥 9.1 | -                                                                                         |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jackson-databind-2.8.9.jar <a href="#dep-9303ad21" id="dep-9303ad21"></a>

* **Version:** 2.8.9
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/WEB-INF/lib/jackson-databind-2.8.9.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (25)</summary>

* [CVE-2018-14721](https://nvd.nist.gov/vuln/detail/CVE-2018-14721) \[CRITICAL] (🟥 10.0) - [CWE-918](https://cwe.mitre.org/data/definitions/918.html)
* [CVE-2017-15095](https://nvd.nist.gov/vuln/detail/CVE-2017-15095) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2017-17485](https://nvd.nist.gov/vuln/detail/CVE-2017-17485) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-infinispan-9.4.6.v20170531.jar <a href="#dep-aee47a76" id="dep-aee47a76"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/jetty-infinispan-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2019-10158](https://nvd.nist.gov/vuln/detail/CVE-2019-10158) \[CRITICAL] (🟥 9.8) - [CWE-384](https://cwe.mitre.org/data/definitions/384.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> cdi-core-9.4.6.v20170531.jar <a href="#dep-40d538d7" id="dep-40d538d7"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/cdi-core-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> fcgi-server-9.4.6.v20170531.jar <a href="#dep-db193558" id="dep-db193558"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/fcgi/fcgi-server-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> http2-common-9.4.6.v20170531.jar <a href="#dep-f6dba558" id="dep-f6dba558"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/http2/http2-common-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> http2-server-9.4.6.v20170531.jar <a href="#dep-355ddf75" id="dep-355ddf75"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/http2/http2-server-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> javax-websocket-server-impl-9.4.6.v20170531.jar <a href="#dep-1dce50ad" id="dep-1dce50ad"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/websocket/javax-websocket-server-impl-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-io-9.4.6.v20170531.jar <a href="#dep-c123da23" id="dep-c123da23"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/bin/_lib/jar/jetty/jetty-io-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-memcached-sessions-9.4.6.v20170531.jar <a href="#dep-756ac004" id="dep-756ac004"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/jetty-memcached-sessions-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-server-9.4.6.v20170531.jar <a href="#dep-d2cb49a8" id="dep-d2cb49a8"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/jetty-server-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jetty-spring-9.4.6.v20170531.jar <a href="#dep-a8cb05cf" id="dep-a8cb05cf"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/spring/jetty-spring-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar <a href="#dep-63450ea8" id="dep-63450ea8"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> start.jar <a href="#dep-abacd9e4" id="dep-abacd9e4"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/start.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> websocket-server-9.4.6.v20170531.jar <a href="#dep-48c18109" id="dep-48c18109"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/app/jetty/lib/websocket/websocket-server-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> websocket-servlet-9.4.6.v20170531.jar <a href="#dep-3570cb2b" id="dep-3570cb2b"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/bin/_lib/jar/jetty/websocket-servlet-9.4.6.v20170531.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2017-7657](https://nvd.nist.gov/vuln/detail/CVE-2017-7657) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
* [CVE-2017-7658](https://nvd.nist.gov/vuln/detail/CVE-2017-7658) \[CRITICAL] (🟥 9.8) - [CWE-444](https://cwe.mitre.org/data/definitions/444.html)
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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> postgresql-42.2.5.jar <a href="#dep-a58dd4ec" id="dep-a58dd4ec"></a>

* **Version:** 42.2.5
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/WEB-INF/lib/postgresql-42.2.5.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2022-21724](https://nvd.nist.gov/vuln/detail/CVE-2022-21724) \[CRITICAL] (🟥 9.8) - [CWE-665](https://cwe.mitre.org/data/definitions/665.html)
* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> spring-core-3.0.2.RELEASE.jar <a href="#dep-a0df57de" id="dep-a0df57de"></a>

* **Version:** 3.0.2.RELEASE
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/WEB-INF/lib/spring-core-3.0.2.RELEASE.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2018-1270](https://nvd.nist.gov/vuln/detail/CVE-2018-1270) \[CRITICAL] (🟥 9.8) - [CWE-358](https://cwe.mitre.org/data/definitions/358.html)
* [CVE-2022-22965](https://nvd.nist.gov/vuln/detail/CVE-2022-22965) \[CRITICAL] (🟥 9.8) - [CWE-94](https://cwe.mitre.org/data/definitions/94.html)\
  🔴 **CISA Known Exploited** (Due: 2022-04-25)
  * **CISA 정보:**
    * Product: Spring Framework
    * Name: Spring Framework JDK 9+ Remote Code Execution Vulnerability
    * Date Added: 2022-04-04
    * Due Date: 2022-04-25
    * Required Action: Apply updates per vendor instructions.
    * Description: Spring MVC or Spring WebFlux application running on JDK 9+ may be vulnerable to remote code execution (RCE) via data binding.

</details>

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> commons-fileupload-1.3.jar <a href="#dep-e39a155e" id="dep-e39a155e"></a>

* **Version:** 1.3
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/WEB-INF/lib/commons-fileupload-1.3.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2016-1000031](https://nvd.nist.gov/vuln/detail/CVE-2016-1000031) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)

</details>

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> dom4j-1.6.1.jar <a href="#dep-600bac77" id="dep-600bac77"></a>

* **Version:** 1.6.1
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/WEB-INF/lib/dom4j-1.6.1.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-10683](https://nvd.nist.gov/vuln/detail/CVE-2020-10683) \[CRITICAL] (🟥 9.8) - [CWE-611](https://cwe.mitre.org/data/definitions/611.html)

</details>

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jquery.js <a href="#dep-6bfdbe6f" id="dep-6bfdbe6f"></a>

* **Version:** 2.0.3
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/css/plan/jquery.js`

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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> jquery.min.js <a href="#dep-83221a05" id="dep-83221a05"></a>

* **Version:** 2.0.3
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/libs/jquery.min.js`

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

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> lodash.min.js <a href="#dep-f84b0258" id="dep-f84b0258"></a>

* **Version:** 1.3.1
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/libs/lodash.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2019-10744](https://nvd.nist.gov/vuln/detail/CVE-2019-10744) \[CRITICAL] (🟥 9.1) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### mfs\_v5.0.241230.install.linux\_x86\_64.tar >> xmlbeans-2.3.0.jar <a href="#dep-bf4e2cab" id="dep-bf4e2cab"></a>

* **Version:** 2.3.0
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.install.linux_x86_64.tgz/mfs_v5.0.241230.install.linux_x86_64.tar/mfs_v5.0.241230.install.linux_x86_64/svc/www/WEB-INF/lib/xmlbeans-2.3.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-23926](https://nvd.nist.gov/vuln/detail/CVE-2021-23926) \[CRITICAL] (🟥 9.1) - [CWE-776](https://cwe.mitre.org/data/definitions/776.html)

</details>
