---
hidden: true
---

# InterMax

본 문서는 **InterMax 제품군에 포함된 오픈소스 라이브러리**를 대상으로\
보안 취약점이 존재하는지 확인한 **요약 분석 결과 안내 문서**입니다.

분석은 **OWASP Dependency-Check** 도구를 사용하여 수행되었으며,\
제품 패키지에 포함된 라이브러리 정보를 기준으로\
공개된 보안 취약점 데이터베이스(NVD 등)와 비교해 취약점 여부를 확인합니다.

***

### 요약 리포트에서 확인할 수 있는 내용

* **1) 기본 정보**
  * 검사일, 대상 프로그램명 등 리포트 메타 정보
*   **2) 심각도별 취약 컴포넌트 개수**

    * CRITICAL / HIGH / MEDIUM / LOW 기준으로 취약점이 매칭된 컴포넌트 개수를 집계한 표를 제공합니다.

    > ※ 여기서 “Count”는 취약점 건수가 아니라,\
    > 해당 심각도의 취약점이 1개 이상 매칭된 컴포넌트(라이브러리/파일) 개수입니다.\
    > (동일 컴포넌트에 여러 CVE가 매칭될 수 있습니다.)
* **3) OWASP Dependency-Check 원문 보안 리포트 다운로드 링크**
  * 점검 결과 전체(탐지 근거, CVE 상세, 파일 경로 등)를 확인할 수 있도록\
    **OWASP Dependency-Check 원문 리포트(HTML/JSON 등) ZIP 다운로드 링크**를 제공합니다.
* **4) 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약 (표)**
  * 아래 조건 중 하나라도 해당하는 라이브러리만 선별하여 요약 표로 제공합니다.
    * **CRITICAL 등급(CVSS 9.0 이상) 취약점 포함**
    * **CISA KEV(🔴)로 분류된 취약점 포함**
  * 요약 표에는 다음 항목이 포함됩니다.
    * 라이브러리(Dependency) / 버전(Version)
    * 취약점 수
    * 최고 CVSS 점수
    * CISA KEV 포함 여부 및 KEV CVE 목록
*   **5) CRITICAL 및 KEV 상세(라이브러리별 카드)**

    * 요약 표에 포함된 라이브러리를 대상으로,\
      아래 정보를 라이브러리별 카드 형태로 제공합니다.
      * 라이브러리 버전 / 실제 파일 경로
      * 매칭된 CVE 목록(심각도, CVSS, CWE 등)
      * (해당 시) CISA KEV 정보(제품/설명/조치기한 등)

    > ※ CRITICAL 취약점 및 CISA KEV가 없는 경우,\
    > 라이브러리 요약/상세 섹션은 표시되지 않을 수 있습니다.

***

### 참고 사항

* 🔴 **CISA KEV로 표시된 취약점**은\
  CVSS 점수와 관계없이 **실제 공격에 악용된 이력이 확인된 취약점**으로,\
  가장 우선적으로 패치 또는 완화 조치 검토가 필요합니다.
* 본 리포트는 **정적 매칭 기반 결과**이므로,\
  실제 영향 여부는 아래 요소에 따라 달라질 수 있습니다.
  * 해당 라이브러리가 실제로 실행/사용되는지
  * 취약 기능이 활성화되어 있는지
  * 네트워크 노출 / 권한 / 구성 등 운영 환경 조건
* 보다 상세한 취약점 정보(CVE 설명, CWE, 파일 경로 등)는\
  각 리포트에 포함된 **OWASP Dependency-Check 원문 리포트**를 참고하시기 바랍니다.

***

### 용어 간단 설명

*   **OWASP Dependency-Check**

    오픈소스 라이브러리의 **이름과 버전 정보**를 기준으로 공개 취약점 데이터베이스(NVD 등)와 비교하여 CVE 취약점 존재 여부를 분석하는 도구입니다.
*   **CVE (Common Vulnerabilities and Exposures)**

    공개적으로 등록된 보안 취약점 식별자입니다.\
    각 취약점은 `CVE-YYYY-NNNNN` 형식으로 관리됩니다.
*   **CVSS (Common Vulnerability Scoring System)**

    취약점의 위험도를 수치로 표현한 점수 체계(0.0 \~ 10.0)입니다.

    * 9.0 \~ 10.0 : CRITICAL
    * 7.0 \~ 8.9 : HIGH
    * 4.0 \~ 6.9 : MEDIUM
    * 0.1 \~ 3.9 : LOW
*   **CISA Known Exploited Vulnerabilities (KEV)**

    미국 CISA에서 관리하는 목록으로, **실제 공격에 사용된 사례가 확인된 취약점**만 포함됩니다.
*   **CWE (Common Weakness Enumeration)**

    취약점의 **근본 원인(취약한 코드 유형)** 을 분류한 체계입니다.

***

### 참고 출처 (References)

> 본 분석은 **OWASP Dependency-Check**를 기반으로 수행되었으며,\
> **NVD(National Vulnerability Database)** 를 기본 취약점 데이터 소스로 사용하고\
> **CISA Known Exploited Vulnerabilities(KEV) Catalog** 를 추가 참조하여\
> 실제 악용 여부를 함께 판단합니다.

* **OWASP Dependency-Check**
  * [https://owasp.org/www-project-dependency-check/](https://owasp.org/www-project-dependency-check/)
  * [https://github.com/jeremylong/DependencyCheck](https://github.com/jeremylong/DependencyCheck)
* **NVD (National Vulnerability Database)**
  * [https://nvd.nist.gov/](https://nvd.nist.gov/)
* **CISA Known Exploited Vulnerabilities Catalog**
  * [https://www.cisa.gov/known-exploited-vulnerabilities-catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
* **MITRE CVE / CWE**
  * [https://cve.mitre.org/](https://cve.mitre.org/)
  * [https://cwe.mitre.org/](https://cwe.mitre.org/)
