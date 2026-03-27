# \[ \[MFT]\[PlatformJS]\[231018.04].zip ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: \[MFT]_\[PlatformJS]_\[231018.04].zip

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |    30 |
| HIGH     |    12 |
| MEDIUM   |    16 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/MFT/5.4.3_2025/_MFT___PlatformJS___231018.04__dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                                                                    | Version          | 취약점 수 | 최고 CVSS | CISA KEV                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------- | ----: | ------: | ----------------------------------------------------------------------------------------- |
| [jetty-infinispan-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-2e9fcfba)                        | 9.3.8.v20160314  |     5 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [cdi-core-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-02e10429)                                | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [fcgi-server-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-13e4f1f6)                             | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-common-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-b3d265d8)                            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-server-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-6c6a26e7)                            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [javax-websocket-server-impl-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-6b08db70)             | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-infinispan-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-5e092766)                       | 9.3.11.v20160721 |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-monitor-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-e58cfce9)                           | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-server-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-63fbf735)                            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-spring-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-7d33fc94)                            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-ddb6e755)            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-server-9.3.8.v20160314.jar](_mft___platformjs___231018.04__security-report.md#dep-39b3dd95)                        | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [cdi-core-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-ce0ef914)                               | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [eclipse-jetty-starters-util.jar](_mft___platformjs___231018.04__security-report.md#dep-379b6b8b)                             | 3.9.0            |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [fcgi-server-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-2b769255)                            | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-common-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-6060fc37)                           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-server-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-7d6cd006)                           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-18bc4ccf) | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-monitor-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-428f52e2)                          | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-server-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-10c4a23f)                           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-spring-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-300f71f6)                           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-d196aca2)           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [start.jar](_mft___platformjs___231018.04__security-report.md#dep-6b97c058)                                                   | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [javax-websocket-server-impl-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-f1366ef4)            | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-http-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-87827650)                             | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-server-9.3.11.v20160721.jar](_mft___platformjs___231018.04__security-report.md#dep-408b4d77)                       | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jquery-3.1.1.js](_mft___platformjs___231018.04__security-report.md#dep-df868c8b)                                             | 3.1.1            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-1.10.2.js](_mft___platformjs___231018.04__security-report.md#dep-a633f41e)                                            | 1.10.2           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-2.1.3.min.js](_mft___platformjs___231018.04__security-report.md#dep-aa5cf4bb)                                         | 2.1.3.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-3.3.1.min.js](_mft___platformjs___231018.04__security-report.md#dep-62d3505f)                                         | 3.3.1.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.min.js](_mft___platformjs___231018.04__security-report.md#dep-8e122c2e)                                               | 1.10.2           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.min.js](_mft___platformjs___231018.04__security-report.md#dep-a8e45b4b)                                               | 1.8.2            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [zlib1.dll](_mft___platformjs___231018.04__security-report.md#dep-eabea4bb)                                                   | zlib1            |     3 |  🟥 9.8 | -                                                                                         |
| [Chart.js](_mft___platformjs___231018.04__security-report.md#dep-0b5a1130)                                                    | 1.0.2            |     1 |  🟥 9.8 | -                                                                                         |
| [postgresql-42.3.3.jar](_mft___platformjs___231018.04__security-report.md#dep-7d32205a)                                       | 42.3.3           |     1 |  🟥 9.8 | -                                                                                         |
| [xmlbeans-2.6.0.jar](_mft___platformjs___231018.04__security-report.md#dep-cc3d7251)                                          | 2.6.0            |     1 |  🟥 9.1 | -                                                                                         |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### jetty-infinispan-9.3.8.v20160314.jar <a href="#dep-2e9fcfba" id="dep-2e9fcfba"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/jetty-infinispan-9.3.8.v20160314.jar`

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

#### cdi-core-9.3.8.v20160314.jar <a href="#dep-02e10429" id="dep-02e10429"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/cdi-core-9.3.8.v20160314.jar`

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

#### fcgi-server-9.3.8.v20160314.jar <a href="#dep-13e4f1f6" id="dep-13e4f1f6"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/fcgi/fcgi-server-9.3.8.v20160314.jar`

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

#### http2-common-9.3.8.v20160314.jar <a href="#dep-b3d265d8" id="dep-b3d265d8"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/http2/http2-common-9.3.8.v20160314.jar`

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

#### http2-server-9.3.8.v20160314.jar <a href="#dep-6c6a26e7" id="dep-6c6a26e7"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/http2/http2-server-9.3.8.v20160314.jar`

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

#### javax-websocket-server-impl-9.3.8.v20160314.jar <a href="#dep-6b08db70" id="dep-6b08db70"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/websocket/javax-websocket-server-impl-9.3.8.v20160314.jar`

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

#### jetty-infinispan-9.3.11.v20160721.jar <a href="#dep-5e092766" id="dep-5e092766"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/jetty-infinispan-9.3.11.v20160721.jar`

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

#### jetty-monitor-9.3.8.v20160314.jar <a href="#dep-e58cfce9" id="dep-e58cfce9"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/monitor/jetty-monitor-9.3.8.v20160314.jar`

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

#### jetty-server-9.3.8.v20160314.jar <a href="#dep-63fbf735" id="dep-63fbf735"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/jetty-server-9.3.8.v20160314.jar`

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

#### jetty-spring-9.3.8.v20160314.jar <a href="#dep-7d33fc94" id="dep-7d33fc94"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/spring/jetty-spring-9.3.8.v20160314.jar`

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

#### org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar <a href="#dep-ddb6e755" id="dep-ddb6e755"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar`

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

#### websocket-server-9.3.8.v20160314.jar <a href="#dep-39b3dd95" id="dep-39b3dd95"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/websocket/websocket-server-9.3.8.v20160314.jar`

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

#### cdi-core-9.3.11.v20160721.jar <a href="#dep-ce0ef914" id="dep-ce0ef914"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/cdi-core-9.3.11.v20160721.jar`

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

#### eclipse-jetty-starters-util.jar <a href="#dep-379b6b8b" id="dep-379b6b8b"></a>

* **Version:** 3.9.0
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jar/eclipse-jetty-starters-util.jar`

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

#### fcgi-server-9.3.11.v20160721.jar <a href="#dep-2b769255" id="dep-2b769255"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/fcgi/fcgi-server-9.3.11.v20160721.jar`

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

#### http2-common-9.3.11.v20160721.jar <a href="#dep-6060fc37" id="dep-6060fc37"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/http2/http2-common-9.3.11.v20160721.jar`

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

#### http2-server-9.3.11.v20160721.jar <a href="#dep-7d6cd006" id="dep-7d6cd006"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/http2/http2-server-9.3.11.v20160721.jar`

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

#### jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar <a href="#dep-18bc4ccf" id="dep-18bc4ccf"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar`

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

#### jetty-monitor-9.3.11.v20160721.jar <a href="#dep-428f52e2" id="dep-428f52e2"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/monitor/jetty-monitor-9.3.11.v20160721.jar`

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

#### jetty-server-9.3.11.v20160721.jar <a href="#dep-10c4a23f" id="dep-10c4a23f"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/jetty-server-9.3.11.v20160721.jar`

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

#### jetty-spring-9.3.11.v20160721.jar <a href="#dep-300f71f6" id="dep-300f71f6"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/spring/jetty-spring-9.3.11.v20160721.jar`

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

#### org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar <a href="#dep-d196aca2" id="dep-d196aca2"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar`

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

#### start.jar <a href="#dep-6b97c058" id="dep-6b97c058"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/bin/jetty/start.jar`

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

#### javax-websocket-server-impl-9.3.11.v20160721.jar <a href="#dep-f1366ef4" id="dep-f1366ef4"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/WEB-INF/lib/javax-websocket-server-impl-9.3.11.v20160721.jar`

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

#### jetty-http-9.3.11.v20160721.jar <a href="#dep-87827650" id="dep-87827650"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/WEB-INF/lib/jetty-http-9.3.11.v20160721.jar`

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

#### websocket-server-9.3.11.v20160721.jar <a href="#dep-408b4d77" id="dep-408b4d77"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/WEB-INF/lib/websocket-server-9.3.11.v20160721.jar`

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

#### zlib1.dll <a href="#dep-eabea4bb" id="dep-eabea4bb"></a>

* **Version:** zlib1
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/utils/win/zlib1.dll`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2002-0059](https://nvd.nist.gov/vuln/detail/CVE-2002-0059) \[CRITICAL] (🟥 9.8) - [CWE-415](https://cwe.mitre.org/data/definitions/415.html)
* [CVE-2022-37434](https://nvd.nist.gov/vuln/detail/CVE-2022-37434) \[CRITICAL] (🟥 9.8) - [CWE-787](https://cwe.mitre.org/data/definitions/787.html)
* [CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853) \[CRITICAL] (🟥 9.8) - [CWE-190](https://cwe.mitre.org/data/definitions/190.html)

</details>

#### Chart.js <a href="#dep-0b5a1130" id="dep-0b5a1130"></a>

* **Version:** 1.0.2
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/MAXGAUGE/lib/Chart.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-7746](https://nvd.nist.gov/vuln/detail/CVE-2020-7746) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### jquery-3.1.1.js <a href="#dep-df868c8b" id="dep-df868c8b"></a>

* **Version:** 3.1.1
* **File Path:** `/home/maxgauge/exem_files/MFT/5.4.3_2025/[MFT]_[PlatformJS]_[231018.04].zip/PlatformJS/svc/www/utils/dashboard/lib/jquery-3.1.1.js`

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

#### jquery-1.10.2.js <a href="#dep-a633f41e" id="dep-a633f41e"></a>

* **Version:** 1.10.2
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/MAXGAUGE/lib/handsontable/lib/jquery-1.10.2.js`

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

#### jquery-2.1.3.min.js <a href="#dep-aa5cf4bb" id="dep-aa5cf4bb"></a>

* **Version:** 2.1.3.min
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/MAXGAUGE/lib/jquery-2.1.3.min.js`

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

#### jquery-3.3.1.min.js <a href="#dep-62d3505f" id="dep-62d3505f"></a>

* **Version:** 3.3.1.min
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/MAXGAUGE/lib/jquery-3.3.1.min.js`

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

#### jquery.min.js <a href="#dep-8e122c2e" id="dep-8e122c2e"></a>

* **Version:** 1.10.2
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/MAXGAUGE/lib/handsontable/lib/jquery.min.js`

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

#### jquery.min.js <a href="#dep-a8e45b4b" id="dep-a8e45b4b"></a>

* **Version:** 1.8.2
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/MAXGAUGE/lib/handsontable/src/3rdparty/walkontable/test/jasmine/lib/jquery.min.js`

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

#### postgresql-42.3.3.jar <a href="#dep-7d32205a" id="dep-7d32205a"></a>

* **Version:** 42.3.3
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/WEB-INF/lib/postgresql-42.3.3.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### xmlbeans-2.6.0.jar <a href="#dep-cc3d7251" id="dep-cc3d7251"></a>

* **Version:** 2.6.0
* **File Path:** `/tmp/dctemp61a5cfe3-a241-421d-a96c-465d8bb54ff0/check6141625459085534581tmp/1/PlatformJS/svc/www/WEB-INF/lib/xmlbeans-2.6.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-23926](https://nvd.nist.gov/vuln/detail/CVE-2021-23926) \[CRITICAL] (🟥 9.1) - [CWE-776](https://cwe.mitre.org/data/definitions/776.html)

</details>
