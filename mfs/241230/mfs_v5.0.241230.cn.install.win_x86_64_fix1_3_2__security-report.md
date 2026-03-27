# \[ mfs\_v5.0.241230.cn.install.win\_x86\_64\_fix1(3\_2).zip ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: mfs\_v5.0.241230.cn.install.win\_x86\_64\_fix1(3\_2).zip

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |    22 |
| HIGH     |    13 |
| MEDIUM   |    11 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                                                                          | Version         | 취약점 수 | 최고 CVSS | CISA KEV                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------- | --------------- | ----: | ------: | ----------------------------------------------------------------------------------------- |
| [jetty-infinispan-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-500b1a97)             | 9.4.6.v20170531 |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [cdi-core-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-57d3828b)                     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [fcgi-server-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-3f25b59f)                  | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-common-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-dd697f17)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-server-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-616ae36a)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [javax-websocket-server-impl-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-5a8852af)  | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-io-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-a94ef970)                     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-memcached-sessions-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-fac5efe9)     | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-server-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-e9c5f12f)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-spring-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-348eade6)                 | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-f893facd) | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [start.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-263aafd2)                                        | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-server-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-64e13194)             | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-servlet-9.4.6.v20170531.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-dcc499b6)            | 9.4.6.v20170531 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [spring-core-3.0.2.RELEASE.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-232994d5)                    | 3.0.2.RELEASE   |     2 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2022-22965">CVE-2022-22965</a></p> |
| [jquery.js](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-9ccc8810)                                        | 2.0.3           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.min.js](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-fadf30e3)                                    | 2.0.3           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jackson-databind-2.8.9.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-13f44089)                       | 2.8.9           |    25 | 🟥 10.0 | -                                                                                         |
| [postgresql-42.2.5.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-5ad7ada6)                            | 42.2.5          |     2 |  🟥 9.8 | -                                                                                         |
| [commons-fileupload-1.3.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-364d1aa6)                       | 1.3             |     1 |  🟥 9.8 | -                                                                                         |
| [dom4j-1.6.1.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-e97097c1)                                  | 1.6.1           |     1 |  🟥 9.8 | -                                                                                         |
| [jfreechart-1.5.4.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-d29f67fb)                             | 1.5.4           |     1 |  🟥 9.1 | -                                                                                         |
| [lodash.min.js](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-8bea2a55)                                    | 1.3.1           |     1 |  🟥 9.1 | -                                                                                         |
| [xmlbeans-2.3.0.jar](mfs_v5.0.241230.cn.install.win_x86_64_fix1_3_2__security-report.md#dep-030d0a5f)                               | 2.3.0           |     1 |  🟥 9.1 | -                                                                                         |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### jackson-databind-2.8.9.jar <a href="#dep-13f44089" id="dep-13f44089"></a>

* **Version:** 2.8.9
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/WEB-INF/lib/jackson-databind-2.8.9.jar`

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

#### jetty-infinispan-9.4.6.v20170531.jar <a href="#dep-500b1a97" id="dep-500b1a97"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/jetty-infinispan-9.4.6.v20170531.jar`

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

#### cdi-core-9.4.6.v20170531.jar <a href="#dep-57d3828b" id="dep-57d3828b"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/cdi-core-9.4.6.v20170531.jar`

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

#### fcgi-server-9.4.6.v20170531.jar <a href="#dep-3f25b59f" id="dep-3f25b59f"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/fcgi/fcgi-server-9.4.6.v20170531.jar`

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

#### http2-common-9.4.6.v20170531.jar <a href="#dep-dd697f17" id="dep-dd697f17"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/http2/http2-common-9.4.6.v20170531.jar`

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

#### http2-server-9.4.6.v20170531.jar <a href="#dep-616ae36a" id="dep-616ae36a"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/http2/http2-server-9.4.6.v20170531.jar`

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

#### javax-websocket-server-impl-9.4.6.v20170531.jar <a href="#dep-5a8852af" id="dep-5a8852af"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/websocket/javax-websocket-server-impl-9.4.6.v20170531.jar`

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

#### jetty-io-9.4.6.v20170531.jar <a href="#dep-a94ef970" id="dep-a94ef970"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/bin/_lib/jar/jetty/jetty-io-9.4.6.v20170531.jar`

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

#### jetty-memcached-sessions-9.4.6.v20170531.jar <a href="#dep-fac5efe9" id="dep-fac5efe9"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/jetty-memcached-sessions-9.4.6.v20170531.jar`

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

#### jetty-server-9.4.6.v20170531.jar <a href="#dep-e9c5f12f" id="dep-e9c5f12f"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/jetty-server-9.4.6.v20170531.jar`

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

#### jetty-spring-9.4.6.v20170531.jar <a href="#dep-348eade6" id="dep-348eade6"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/spring/jetty-spring-9.4.6.v20170531.jar`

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

#### org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar <a href="#dep-f893facd" id="dep-f893facd"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.4.6.v20170531.jar`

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

#### start.jar <a href="#dep-263aafd2" id="dep-263aafd2"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/start.jar`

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

#### websocket-server-9.4.6.v20170531.jar <a href="#dep-64e13194" id="dep-64e13194"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/app/jetty/lib/websocket/websocket-server-9.4.6.v20170531.jar`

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

#### websocket-servlet-9.4.6.v20170531.jar <a href="#dep-dcc499b6" id="dep-dcc499b6"></a>

* **Version:** 9.4.6.v20170531
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/bin/_lib/jar/jetty/websocket-servlet-9.4.6.v20170531.jar`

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

#### postgresql-42.2.5.jar <a href="#dep-5ad7ada6" id="dep-5ad7ada6"></a>

* **Version:** 42.2.5
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/WEB-INF/lib/postgresql-42.2.5.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2022-21724](https://nvd.nist.gov/vuln/detail/CVE-2022-21724) \[CRITICAL] (🟥 9.8) - [CWE-665](https://cwe.mitre.org/data/definitions/665.html)
* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### spring-core-3.0.2.RELEASE.jar <a href="#dep-232994d5" id="dep-232994d5"></a>

* **Version:** 3.0.2.RELEASE
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/WEB-INF/lib/spring-core-3.0.2.RELEASE.jar`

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

#### commons-fileupload-1.3.jar <a href="#dep-364d1aa6" id="dep-364d1aa6"></a>

* **Version:** 1.3
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/WEB-INF/lib/commons-fileupload-1.3.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2016-1000031](https://nvd.nist.gov/vuln/detail/CVE-2016-1000031) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)

</details>

#### dom4j-1.6.1.jar <a href="#dep-e97097c1" id="dep-e97097c1"></a>

* **Version:** 1.6.1
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/WEB-INF/lib/dom4j-1.6.1.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-10683](https://nvd.nist.gov/vuln/detail/CVE-2020-10683) \[CRITICAL] (🟥 9.8) - [CWE-611](https://cwe.mitre.org/data/definitions/611.html)

</details>

#### jfreechart-1.5.4.jar <a href="#dep-d29f67fb" id="dep-d29f67fb"></a>

* **Version:** 1.5.4
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/WEB-INF/lib/jfreechart-1.5.4.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2024-22949](https://nvd.nist.gov/vuln/detail/CVE-2024-22949) \[CRITICAL] (🟥 9.1) - [CWE-125](https://cwe.mitre.org/data/definitions/125.html)

</details>

#### jquery.js <a href="#dep-9ccc8810" id="dep-9ccc8810"></a>

* **Version:** 2.0.3
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/css/plan/jquery.js`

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

#### jquery.min.js <a href="#dep-fadf30e3" id="dep-fadf30e3"></a>

* **Version:** 2.0.3
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/libs/jquery.min.js`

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

#### lodash.min.js <a href="#dep-8bea2a55" id="dep-8bea2a55"></a>

* **Version:** 1.3.1
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/libs/lodash.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2019-10744](https://nvd.nist.gov/vuln/detail/CVE-2019-10744) \[CRITICAL] (🟥 9.1) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### xmlbeans-2.3.0.jar <a href="#dep-030d0a5f" id="dep-030d0a5f"></a>

* **Version:** 2.3.0
* **File Path:** `/home/maxgauge/exem_files/MFS/241230/mfs_v5.0.241230.cn.install.win_x86_64_fix1(3_2).zip/svc/www/WEB-INF/lib/xmlbeans-2.3.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-23926](https://nvd.nist.gov/vuln/detail/CVE-2021-23926) \[CRITICAL] (🟥 9.1) - [CWE-776](https://cwe.mitre.org/data/definitions/776.html)

</details>
