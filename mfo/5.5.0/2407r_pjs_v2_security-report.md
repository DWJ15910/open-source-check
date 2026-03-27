# \[ 2407R\_PJS\_V2.zip ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: 2407R\_PJS\_V2.zip

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |    45 |
| HIGH     |    12 |
| MEDIUM   |    11 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/MFO/5.5.0/2407R_PJS_V2_dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                                                    | Version          | 취약점 수 | 최고 CVSS | CISA KEV                                                                                  |
| ------------------------------------------------------------------------------------------------------------- | ---------------- | ----: | ------: | ----------------------------------------------------------------------------------------- |
| [jetty-infinispan-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-23773731)                          | 9.3.8.v20160314  |     5 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [cdi-core-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-f84974e5)                                  | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [fcgi-server-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-e0b226bf)                               | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-common-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-3083bafb)                              | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-server-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-4b4ade89)                              | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [javax-websocket-server-impl-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-adb3dfde)               | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-infinispan-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-8f6a2aa5)                         | 9.3.11.v20160721 |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-monitor-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-6bd513aa)                             | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-server-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-f12673f8)                              | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-spring-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-fbeafb98)                              | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-29d84520)              | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test-mock-resources-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-86b39e53)                       | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-server-9.3.8.v20160314.jar](2407r_pjs_v2_security-report.md#dep-851e702b)                          | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [async-rest.war (shaded: example-async-rest-webapp)](2407r_pjs_v2_security-report.md#dep-bd2b7120)            | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [async-rest.war >> example-async-rest-jar-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-b7bd72b5) | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [async-rest.war >> jetty-io-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-21d17b7a)               | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [cdi-core-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-c1de1a8f)                                 | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [eclipse-jetty-starters-util.jar](2407r_pjs_v2_security-report.md#dep-eab2faaa)                               | 3.9.0            |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [fcgi-server-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-be4d4cc8)                              | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-common-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-5ab4cf9e)                             | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-server-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-2cf5dec9)                             | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-bf8a9a8c)   | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-monitor-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-b37f2559)                            | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-server-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-5eb00641)                             | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-spring-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-9ef553a0)                             | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-023d75b7)             | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [start.jar](2407r_pjs_v2_security-report.md#dep-39f9ab69)                                                     | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test-jaas.war (shaded: test-jaas-webapp)](2407r_pjs_v2_security-report.md#dep-1d1c6baa)                      | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test-jndi.war (shaded: test-jndi-webapp)](2407r_pjs_v2_security-report.md#dep-f9abff18)                      | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test-mock-resources-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-d9c64b94)                      | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test-spec.war (shaded: test-spec-webapp)](2407r_pjs_v2_security-report.md#dep-3984fcfd)                      | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test-spec.war >> jetty-util-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-a87aaa65)              | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test-spec.war >> test-web-fragment-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-d088bc94)       | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test.war (shaded: test-jetty-webapp)](2407r_pjs_v2_security-report.md#dep-2d33d318)                          | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test.war](2407r_pjs_v2_security-report.md#dep-75a61ef2)                                                      | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test.war >> jetty-io-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-b24f99ab)                     | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [test.war >> websocket-servlet-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-53e30f45)            | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [xref-proxy.war (shaded: test-proxy-webapp)](2407r_pjs_v2_security-report.md#dep-ec1e2acf)                    | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [xref-proxy.war >> jetty-io-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-b4363cb9)               | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [javax-websocket-server-impl-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-33a257d6)              | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-http-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-8d487abc)                               | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-server-9.3.11.v20160721.jar](2407r_pjs_v2_security-report.md#dep-1b215194)                         | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jquery-3.1.1.js](2407r_pjs_v2_security-report.md#dep-ccb42e19)                                               | 3.1.1            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jasmine-jquery-1.3.1.js](2407r_pjs_v2_security-report.md#dep-4b94993c)                                       | 1.3.1            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [zlib1.dll](2407r_pjs_v2_security-report.md#dep-25885859)                                                     | zlib1            |     3 |  🟥 9.8 | -                                                                                         |
| [Chart.js](2407r_pjs_v2_security-report.md#dep-e15530b3)                                                      | 1.0.2            |     1 |  🟥 9.8 | -                                                                                         |
| [xmlbeans-2.6.0.jar](2407r_pjs_v2_security-report.md#dep-535e3f3f)                                            | 2.6.0            |     1 |  🟥 9.1 | -                                                                                         |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### jetty-infinispan-9.3.8.v20160314.jar <a href="#dep-23773731" id="dep-23773731"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/jetty-infinispan-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (5)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### cdi-core-9.3.8.v20160314.jar <a href="#dep-f84974e5" id="dep-f84974e5"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/cdi-core-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### fcgi-server-9.3.8.v20160314.jar <a href="#dep-e0b226bf" id="dep-e0b226bf"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/fcgi/fcgi-server-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### http2-common-9.3.8.v20160314.jar <a href="#dep-3083bafb" id="dep-3083bafb"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/http2/http2-common-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### http2-server-9.3.8.v20160314.jar <a href="#dep-4b4ade89" id="dep-4b4ade89"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/http2/http2-server-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### javax-websocket-server-impl-9.3.8.v20160314.jar <a href="#dep-adb3dfde" id="dep-adb3dfde"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/websocket/javax-websocket-server-impl-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### jetty-infinispan-9.3.11.v20160721.jar <a href="#dep-8f6a2aa5" id="dep-8f6a2aa5"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/jetty-infinispan-9.3.11.v20160721.jar`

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

#### jetty-monitor-9.3.8.v20160314.jar <a href="#dep-6bd513aa" id="dep-6bd513aa"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/monitor/jetty-monitor-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### jetty-server-9.3.8.v20160314.jar <a href="#dep-f12673f8" id="dep-f12673f8"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/jetty-server-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### jetty-spring-9.3.8.v20160314.jar <a href="#dep-fbeafb98" id="dep-fbeafb98"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/spring/jetty-spring-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar <a href="#dep-29d84520" id="dep-29d84520"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### test-mock-resources-9.3.8.v20160314.jar <a href="#dep-86b39e53" id="dep-86b39e53"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/lib/ext/test-mock-resources-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### websocket-server-9.3.8.v20160314.jar <a href="#dep-851e702b" id="dep-851e702b"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/websocket/websocket-server-9.3.8.v20160314.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (4)</summary>

* [CVE-2016-4800](https://nvd.nist.gov/vuln/detail/CVE-2016-4800) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)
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

#### async-rest.war (shaded: example-async-rest-webapp) <a href="#dep-bd2b7120" id="dep-bd2b7120"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/async-rest.war/META-INF/maven/org.eclipse.jetty.example-async-rest/example-async-rest-webapp/pom.xml`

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

#### async-rest.war >> example-async-rest-jar-9.3.11.v20160721.jar <a href="#dep-b7bd72b5" id="dep-b7bd72b5"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/async-rest.war/WEB-INF/lib/example-async-rest-jar-9.3.11.v20160721.jar`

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

#### async-rest.war >> jetty-io-9.3.11.v20160721.jar <a href="#dep-21d17b7a" id="dep-21d17b7a"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/async-rest.war/WEB-INF/lib/jetty-io-9.3.11.v20160721.jar`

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

#### cdi-core-9.3.11.v20160721.jar <a href="#dep-c1de1a8f" id="dep-c1de1a8f"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/cdi-core-9.3.11.v20160721.jar`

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

#### eclipse-jetty-starters-util.jar <a href="#dep-eab2faaa" id="dep-eab2faaa"></a>

* **Version:** 3.9.0
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jar/eclipse-jetty-starters-util.jar`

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

#### fcgi-server-9.3.11.v20160721.jar <a href="#dep-be4d4cc8" id="dep-be4d4cc8"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/fcgi/fcgi-server-9.3.11.v20160721.jar`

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

#### http2-common-9.3.11.v20160721.jar <a href="#dep-5ab4cf9e" id="dep-5ab4cf9e"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/http2/http2-common-9.3.11.v20160721.jar`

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

#### http2-server-9.3.11.v20160721.jar <a href="#dep-2cf5dec9" id="dep-2cf5dec9"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/http2/http2-server-9.3.11.v20160721.jar`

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

#### jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar <a href="#dep-bf8a9a8c" id="dep-bf8a9a8c"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar`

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

#### jetty-monitor-9.3.11.v20160721.jar <a href="#dep-b37f2559" id="dep-b37f2559"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/monitor/jetty-monitor-9.3.11.v20160721.jar`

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

#### jetty-server-9.3.11.v20160721.jar <a href="#dep-5eb00641" id="dep-5eb00641"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/jetty-server-9.3.11.v20160721.jar`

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

#### jetty-spring-9.3.11.v20160721.jar <a href="#dep-9ef553a0" id="dep-9ef553a0"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/spring/jetty-spring-9.3.11.v20160721.jar`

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

#### org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar <a href="#dep-023d75b7" id="dep-023d75b7"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar`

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

#### start.jar <a href="#dep-39f9ab69" id="dep-39f9ab69"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/start.jar`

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

#### test-jaas.war (shaded: test-jaas-webapp) <a href="#dep-1d1c6baa" id="dep-1d1c6baa"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test-jaas.war/META-INF/maven/org.eclipse.jetty.tests/test-jaas-webapp/pom.xml`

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

#### test-jndi.war (shaded: test-jndi-webapp) <a href="#dep-f9abff18" id="dep-f9abff18"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test-jndi.war/META-INF/maven/org.eclipse.jetty.tests/test-jndi-webapp/pom.xml`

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

#### test-mock-resources-9.3.11.v20160721.jar <a href="#dep-d9c64b94" id="dep-d9c64b94"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/lib/ext/test-mock-resources-9.3.11.v20160721.jar`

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

#### test-spec.war (shaded: test-spec-webapp) <a href="#dep-3984fcfd" id="dep-3984fcfd"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test-spec.war/META-INF/maven/org.eclipse.jetty.tests/test-spec-webapp/pom.xml`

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

#### test-spec.war >> jetty-util-9.3.11.v20160721.jar <a href="#dep-a87aaa65" id="dep-a87aaa65"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test-spec.war/WEB-INF/lib/jetty-util-9.3.11.v20160721.jar`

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

#### test-spec.war >> test-web-fragment-9.3.11.v20160721.jar <a href="#dep-d088bc94" id="dep-d088bc94"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test-spec.war/WEB-INF/lib/test-web-fragment-9.3.11.v20160721.jar`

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

#### test.war (shaded: test-jetty-webapp) <a href="#dep-2d33d318" id="dep-2d33d318"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test.war/META-INF/maven/org.eclipse.jetty/test-jetty-webapp/pom.xml`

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

#### test.war <a href="#dep-75a61ef2" id="dep-75a61ef2"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test.war`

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

#### test.war >> jetty-io-9.3.11.v20160721.jar <a href="#dep-b24f99ab" id="dep-b24f99ab"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test.war/WEB-INF/lib/jetty-io-9.3.11.v20160721.jar`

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

#### test.war >> websocket-servlet-9.3.11.v20160721.jar <a href="#dep-53e30f45" id="dep-53e30f45"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/test.war/WEB-INF/lib/websocket-servlet-9.3.11.v20160721.jar`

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

#### xref-proxy.war (shaded: test-proxy-webapp) <a href="#dep-ec1e2acf" id="dep-ec1e2acf"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/xref-proxy.war/META-INF/maven/org.eclipse.jetty/test-proxy-webapp/pom.xml`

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

#### xref-proxy.war >> jetty-io-9.3.11.v20160721.jar <a href="#dep-b4363cb9" id="dep-b4363cb9"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/bin/jetty/demo-base/webapps/xref-proxy.war/WEB-INF/lib/jetty-io-9.3.11.v20160721.jar`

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

#### javax-websocket-server-impl-9.3.11.v20160721.jar <a href="#dep-33a257d6" id="dep-33a257d6"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp721a0a40-86af-4021-b7ef-32c1a7abea62/check11794148643517522689tmp/1/PlatformJS/svc/www/WEB-INF/lib/javax-websocket-server-impl-9.3.11.v20160721.jar`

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

#### jetty-http-9.3.11.v20160721.jar <a href="#dep-8d487abc" id="dep-8d487abc"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp721a0a40-86af-4021-b7ef-32c1a7abea62/check11794148643517522689tmp/1/PlatformJS/svc/www/WEB-INF/lib/jetty-http-9.3.11.v20160721.jar`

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

#### websocket-server-9.3.11.v20160721.jar <a href="#dep-1b215194" id="dep-1b215194"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp721a0a40-86af-4021-b7ef-32c1a7abea62/check11794148643517522689tmp/1/PlatformJS/svc/www/WEB-INF/lib/websocket-server-9.3.11.v20160721.jar`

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

#### zlib1.dll <a href="#dep-25885859" id="dep-25885859"></a>

* **Version:** zlib1
* **File Path:** `/tmp/dctemp721a0a40-86af-4021-b7ef-32c1a7abea62/check11794148643517522689tmp/1/PlatformJS/utils/win/zlib1.dll`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2002-0059](https://nvd.nist.gov/vuln/detail/CVE-2002-0059) \[CRITICAL] (🟥 9.8) - [CWE-415](https://cwe.mitre.org/data/definitions/415.html)
* [CVE-2022-37434](https://nvd.nist.gov/vuln/detail/CVE-2022-37434) \[CRITICAL] (🟥 9.8) - [CWE-787](https://cwe.mitre.org/data/definitions/787.html)
* [CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853) \[CRITICAL] (🟥 9.8) - [CWE-190](https://cwe.mitre.org/data/definitions/190.html)

</details>

#### jquery-3.1.1.js <a href="#dep-ccb42e19" id="dep-ccb42e19"></a>

* **Version:** 3.1.1
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.0/2407R_PJS_V2.zip/PlatformJS/svc/www/utils/dashboard/lib/jquery-3.1.1.js`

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

#### Chart.js <a href="#dep-e15530b3" id="dep-e15530b3"></a>

* **Version:** 1.0.2
* **File Path:** `/tmp/dctemp721a0a40-86af-4021-b7ef-32c1a7abea62/check11794148643517522689tmp/1/PlatformJS/svc/www/MAXGAUGE/lib/Chart.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-7746](https://nvd.nist.gov/vuln/detail/CVE-2020-7746) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### jasmine-jquery-1.3.1.js <a href="#dep-4b94993c" id="dep-4b94993c"></a>

* **Version:** 1.3.1
* **File Path:** `/tmp/dctemp721a0a40-86af-4021-b7ef-32c1a7abea62/check11794148643517522689tmp/1/PlatformJS/svc/www/MAXGAUGE/manual/resources/bootstrap/libs/jasmine/jasmine-jquery-1.3.1.js`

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

#### xmlbeans-2.6.0.jar <a href="#dep-535e3f3f" id="dep-535e3f3f"></a>

* **Version:** 2.6.0
* **File Path:** `/tmp/dctemp721a0a40-86af-4021-b7ef-32c1a7abea62/check11794148643517522689tmp/1/PlatformJS/svc/www/WEB-INF/lib/xmlbeans-2.6.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-23926](https://nvd.nist.gov/vuln/detail/CVE-2021-23926) \[CRITICAL] (🟥 9.1) - [CWE-776](https://cwe.mitre.org/data/definitions/776.html)

</details>
