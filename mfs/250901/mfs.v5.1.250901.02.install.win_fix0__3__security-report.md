# \[ mfs.v5.1.250901.02.install.win\_fix0\_(3).zip ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: mfs.v5.1.250901.02.install.win\_fix0\_(3).zip

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |    20 |
| HIGH     |    14 |
| MEDIUM   |    13 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/MFS/250901/mfs.v5.1.250901.02.install.win_fix0__3__dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                                                                  | Version         | 취약점 수 | 최고 CVSS | CISA KEV                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------- | --------------- | ----: | ------: | ----------------------------------------------------------------------------------------- |
| [jetty-infinispan-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-5cf9db70)             | 9.4.6.v20170531 |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [cdi-core-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-fe4cf14d)                     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [fcgi-server-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-7b883c11)                  | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-common-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-227fc4e3)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-server-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-89044c2b)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [javax-websocket-server-impl-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-f16170e4)  | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-io-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-5f15cdc5)                     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-memcached-sessions-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-06e26f23)     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-server-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-411c6d71)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-spring-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-920b58b2)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-4f5e9286) | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [start.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-cfc8a348)                                        | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-server-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-5e96c5d7)             | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-servlet-9.4.6.v20170531.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-719099b5)            | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jquery-1.11.3.min.js](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-887a06d6)                             | 1.11.3.min      |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.js](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-e6c2d51f)                                        | 2.0.3           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.min.js](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-58d5008e)                                    | 2.0.3           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jackson-databind-2.8.9.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-c0a87557)                       | 2.8.9           |    25 | 🟥 10.0 | -                                                                                         |
| [postgresql-42.2.5.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-e33ebe2c)                            | 42.2.5          |     2 |  🟥 9.8 | -                                                                                         |
| [commons-fileupload-1.3.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-232aee63)                       | 1.3             |     1 |  🟥 9.8 | -                                                                                         |
| [dom4j-1.6.1.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-ef87e27e)                                  | 1.6.1           |     1 |  🟥 9.8 | -                                                                                         |
| [lodash.min.js](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-98f1a764)                                    | 1.3.1           |     1 |  🟥 9.1 | -                                                                                         |
| [xmlbeans-2.3.0.jar](mfs.v5.1.250901.02.install.win_fix0__3__security-report.md#dep-eb4ea600)                               | 2.3.0           |     1 |  🟥 9.1 | -                                                                                         |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### jackson-databind-2.8.9.jar <a href="#dep-c0a87557" id="dep-c0a87557"></a>

* **Version:** 2.8.9
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/WEB-INF/lib/jackson-databind-2.8.9.jar`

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

#### jetty-infinispan-9.4.6.v20170531.jar <a href="#dep-5cf9db70" id="dep-5cf9db70"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/jetty-infinispan-9.4.6.v20170531.jar`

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

#### cdi-core-9.4.6.v20170531.jar <a href="#dep-fe4cf14d" id="dep-fe4cf14d"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/cdi-core-9.4.6.v20170531.jar`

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

#### fcgi-server-9.4.6.v20170531.jar <a href="#dep-7b883c11" id="dep-7b883c11"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/fcgi/fcgi-server-9.4.6.v20170531.jar`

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

#### http2-common-9.4.6.v20170531.jar <a href="#dep-227fc4e3" id="dep-227fc4e3"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/http2/http2-common-9.4.6.v20170531.jar`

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

#### http2-server-9.4.6.v20170531.jar <a href="#dep-89044c2b" id="dep-89044c2b"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/http2/http2-server-9.4.6.v20170531.jar`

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

#### javax-websocket-server-impl-9.4.6.v20170531.jar <a href="#dep-f16170e4" id="dep-f16170e4"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/websocket/javax-websocket-server-impl-9.4.6.v20170531.jar`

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

#### jetty-io-9.4.6.v20170531.jar <a href="#dep-5f15cdc5" id="dep-5f15cdc5"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/bin/_lib/jar/jetty/jetty-io-9.4.6.v20170531.jar`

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

#### jetty-memcached-sessions-9.4.6.v20170531.jar <a href="#dep-06e26f23" id="dep-06e26f23"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/jetty-memcached-sessions-9.4.6.v20170531.jar`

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

#### jetty-server-9.4.6.v20170531.jar <a href="#dep-411c6d71" id="dep-411c6d71"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/jetty-server-9.4.6.v20170531.jar`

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

#### jetty-spring-9.4.6.v20170531.jar <a href="#dep-920b58b2" id="dep-920b58b2"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/spring/jetty-spring-9.4.6.v20170531.jar`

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

#### org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar <a href="#dep-4f5e9286" id="dep-4f5e9286"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar`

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

#### start.jar <a href="#dep-cfc8a348" id="dep-cfc8a348"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/start.jar`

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

#### websocket-server-9.4.6.v20170531.jar <a href="#dep-5e96c5d7" id="dep-5e96c5d7"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/app/jetty/lib/websocket/websocket-server-9.4.6.v20170531.jar`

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

#### websocket-servlet-9.4.6.v20170531.jar <a href="#dep-719099b5" id="dep-719099b5"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/bin/_lib/jar/jetty/websocket-servlet-9.4.6.v20170531.jar`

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

#### postgresql-42.2.5.jar <a href="#dep-e33ebe2c" id="dep-e33ebe2c"></a>

* **Version:** 42.2.5
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/WEB-INF/lib/postgresql-42.2.5.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2022-21724](https://nvd.nist.gov/vuln/detail/CVE-2022-21724) \[CRITICAL] (🟥 9.8) - [CWE-665](https://cwe.mitre.org/data/definitions/665.html)
* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### commons-fileupload-1.3.jar <a href="#dep-232aee63" id="dep-232aee63"></a>

* **Version:** 1.3
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/WEB-INF/lib/commons-fileupload-1.3.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2016-1000031](https://nvd.nist.gov/vuln/detail/CVE-2016-1000031) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)

</details>

#### dom4j-1.6.1.jar <a href="#dep-ef87e27e" id="dep-ef87e27e"></a>

* **Version:** 1.6.1
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/WEB-INF/lib/dom4j-1.6.1.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-10683](https://nvd.nist.gov/vuln/detail/CVE-2020-10683) \[CRITICAL] (🟥 9.8) - [CWE-611](https://cwe.mitre.org/data/definitions/611.html)

</details>

#### jquery-1.11.3.min.js <a href="#dep-887a06d6" id="dep-887a06d6"></a>

* **Version:** 1.11.3.min
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/libs/jquery-1.11.3.min.js`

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

#### jquery.js <a href="#dep-e6c2d51f" id="dep-e6c2d51f"></a>

* **Version:** 2.0.3
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/css/plan/jquery.js`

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

#### jquery.min.js <a href="#dep-58d5008e" id="dep-58d5008e"></a>

* **Version:** 2.0.3
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/libs/jquery.min.js`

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

#### lodash.min.js <a href="#dep-98f1a764" id="dep-98f1a764"></a>

* **Version:** 1.3.1
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/libs/lodash.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2019-10744](https://nvd.nist.gov/vuln/detail/CVE-2019-10744) \[CRITICAL] (🟥 9.1) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### xmlbeans-2.3.0.jar <a href="#dep-eb4ea600" id="dep-eb4ea600"></a>

* **Version:** 2.3.0
* **File Path:** `/home/maxgauge/exem_files/MFS/250901/mfs.v5.1.250901.02.install.win_fix0_(3).zip/svc/www/WEB-INF/lib/xmlbeans-2.3.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-23926](https://nvd.nist.gov/vuln/detail/CVE-2021-23926) \[CRITICAL] (🟥 9.1) - [CWE-776](https://cwe.mitre.org/data/definitions/776.html)

</details>
