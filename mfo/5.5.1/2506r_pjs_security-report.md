# \[ 2506R\_PJS.zip ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: 2506R\_PJS.zip

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |     5 |
| HIGH     |    34 |
| MEDIUM   |    13 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/MFO/5.5.1/2506R_PJS_dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                   | Version | 취약점 수 | 최고 CVSS | CISA KEV                                                                                  |
| ---------------------------------------------------------------------------- | ------- | ----: | ------: | ----------------------------------------------------------------------------------------- |
| [eclipse-jetty-starters-util.jar](2506r_pjs_security-report.md#dep-9a1f2003) | 3.9.0   |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jquery-3.1.1.js](2506r_pjs_security-report.md#dep-f2820c97)                 | 3.1.1   |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jasmine-jquery-1.3.1.js](2506r_pjs_security-report.md#dep-090f705f)         | 1.3.1   |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jackson-databind-2.4.6.jar](2506r_pjs_security-report.md#dep-62d92f84)      | 2.4.6   |    19 |  🟥 9.8 | -                                                                                         |
| [zlib1.dll](2506r_pjs_security-report.md#dep-a2435afc)                       | zlib1   |     3 |  🟥 9.8 | -                                                                                         |
| [Chart.js](2506r_pjs_security-report.md#dep-fefed8ef)                        | 1.0.2   |     1 |  🟥 9.8 | -                                                                                         |
| [postgresql-42.4.1.jar](2506r_pjs_security-report.md#dep-dc519685)           | 42.4.1  |     1 |  🟥 9.8 | -                                                                                         |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### jackson-databind-2.4.6.jar <a href="#dep-62d92f84" id="dep-62d92f84"></a>

* **Version:** 2.4.6
* **File Path:** `/tmp/dctemp374e922b-1368-44e5-be51-9dcee5a8dd94/check17441653263289232756tmp/1/PlatformJS/svc/www/WEB-INF/lib/jackson-databind-2.4.6.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (19)</summary>

* [CVE-2017-15095](https://nvd.nist.gov/vuln/detail/CVE-2017-15095) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2017-17485](https://nvd.nist.gov/vuln/detail/CVE-2017-17485) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2017-7525](https://nvd.nist.gov/vuln/detail/CVE-2017-7525) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-11307](https://nvd.nist.gov/vuln/detail/CVE-2018-11307) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-14718](https://nvd.nist.gov/vuln/detail/CVE-2018-14718) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-14719](https://nvd.nist.gov/vuln/detail/CVE-2018-14719) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2018-7489](https://nvd.nist.gov/vuln/detail/CVE-2018-7489) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-14379](https://nvd.nist.gov/vuln/detail/CVE-2019-14379) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)
* [CVE-2019-14540](https://nvd.nist.gov/vuln/detail/CVE-2019-14540) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-14892](https://nvd.nist.gov/vuln/detail/CVE-2019-14892) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16335](https://nvd.nist.gov/vuln/detail/CVE-2019-16335) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16942](https://nvd.nist.gov/vuln/detail/CVE-2019-16942) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-16943](https://nvd.nist.gov/vuln/detail/CVE-2019-16943) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-17267](https://nvd.nist.gov/vuln/detail/CVE-2019-17267) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-17531](https://nvd.nist.gov/vuln/detail/CVE-2019-17531) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2019-20330](https://nvd.nist.gov/vuln/detail/CVE-2019-20330) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-8840](https://nvd.nist.gov/vuln/detail/CVE-2020-8840) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-9547](https://nvd.nist.gov/vuln/detail/CVE-2020-9547) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2020-9548](https://nvd.nist.gov/vuln/detail/CVE-2020-9548) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)

</details>

#### eclipse-jetty-starters-util.jar <a href="#dep-9a1f2003" id="dep-9a1f2003"></a>

* **Version:** 3.9.0
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.1/2506R_PJS.zip/PlatformJS/bin/jar/eclipse-jetty-starters-util.jar`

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

#### zlib1.dll <a href="#dep-a2435afc" id="dep-a2435afc"></a>

* **Version:** zlib1
* **File Path:** `/tmp/dctemp374e922b-1368-44e5-be51-9dcee5a8dd94/check17441653263289232756tmp/1/PlatformJS/utils/win/zlib1.dll`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2002-0059](https://nvd.nist.gov/vuln/detail/CVE-2002-0059) \[CRITICAL] (🟥 9.8) - [CWE-415](https://cwe.mitre.org/data/definitions/415.html)
* [CVE-2022-37434](https://nvd.nist.gov/vuln/detail/CVE-2022-37434) \[CRITICAL] (🟥 9.8) - [CWE-787](https://cwe.mitre.org/data/definitions/787.html)
* [CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853) \[CRITICAL] (🟥 9.8) - [CWE-190](https://cwe.mitre.org/data/definitions/190.html)

</details>

#### jquery-3.1.1.js <a href="#dep-f2820c97" id="dep-f2820c97"></a>

* **Version:** 3.1.1
* **File Path:** `/home/maxgauge/exem_files/MFO/5.5.1/2506R_PJS.zip/PlatformJS/svc/www/utils/dashboard/lib/jquery-3.1.1.js`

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

#### Chart.js <a href="#dep-fefed8ef" id="dep-fefed8ef"></a>

* **Version:** 1.0.2
* **File Path:** `/tmp/dctemp374e922b-1368-44e5-be51-9dcee5a8dd94/check17441653263289232756tmp/1/PlatformJS/svc/www/MAXGAUGE/lib/Chart.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-7746](https://nvd.nist.gov/vuln/detail/CVE-2020-7746) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### jasmine-jquery-1.3.1.js <a href="#dep-090f705f" id="dep-090f705f"></a>

* **Version:** 1.3.1
* **File Path:** `/tmp/dctemp374e922b-1368-44e5-be51-9dcee5a8dd94/check17441653263289232756tmp/1/PlatformJS/svc/www/MAXGAUGE/manual/resources/bootstrap/libs/jasmine/jasmine-jquery-1.3.1.js`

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

#### postgresql-42.4.1.jar <a href="#dep-dc519685" id="dep-dc519685"></a>

* **Version:** 42.4.1
* **File Path:** `/tmp/dctemp374e922b-1368-44e5-be51-9dcee5a8dd94/check17441653263289232756tmp/1/PlatformJS/svc/www/WEB-INF/lib/postgresql-42.4.1.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>
