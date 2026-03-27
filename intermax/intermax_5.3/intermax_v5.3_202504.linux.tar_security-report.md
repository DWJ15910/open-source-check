# \[ InterMax\_v5.3\_202504.linux.tar.gz ] OSS Security Report

* 검사일: 2025-12-15
* 대상 프로그램: InterMax\_v5.3\_202504.linux.tar.gz

## CVE 심각도별 취약 컴포넌트 개수

| Severity | Count |
| -------- | ----: |
| CRITICAL |    50 |
| HIGH     |    31 |
| MEDIUM   |    54 |
| LOW      |     0 |

## 리포트 파일 다운로드

[보안 리포트 ZIP 다운로드](https://github.com/Manna-na/oss_dependency_check/raw/dependency_check/Reports/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar_dependency-check-report.zip)

## 🔴 CRITICAL 및 CISA KEV 취약 라이브러리 요약

아래 표는 CRITICAL 등급(CVSS 9.0 이상) 취약점 또는 CISA Known Exploited Vulnerability(KEV) 목록에 포함된 취약점을 가진 라이브러리만 선별하여 정리한 요약 정보입니다.

🔴 KEV로 표시된 라이브러리는 CISA Known Exploited Vulnerability(KEV) 취약점을 포함하고 있으며, 실제 공격에 악용된 이력이 확인된 항목으로 우선적인 조치가 필요합니다.

| Dependency                                                                                                                    | Version          | 취약점 수 | 최고 CVSS | CISA KEV                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------- | ----: | ------: | ----------------------------------------------------------------------------------------- |
| [jetty-infinispan-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-cb02a53d)                        | 9.3.8.v20160314  |     5 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [cdi-core-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-908b0b32)                                | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [fcgi-server-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-7fcd4153)                             | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-common-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-b3ef98f1)                            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-server-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-a3401c61)                            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [javax-websocket-server-impl-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-6ee5d3ab)             | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-infinispan-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-60bb870a)                       | 9.3.11.v20160721 |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-monitor-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-072252d1)                           | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-server-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-65a6f10b)                            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-spring-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-2a2231d3)                            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-b70e284c)            | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-server-9.3.8.v20160314.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-9de83804)                        | 9.3.8.v20160314  |     4 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [cdi-core-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-28881e80)                               | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [eclipse-jetty-starters-util.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-be4d3170)                             | 3.9.0            |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [fcgi-server-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-6506f08e)                            | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-34ba73b0) | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-monitor-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-1c8eb291)                          | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-spring-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-e635524b)                           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [netty-all-4.1.26.Final.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-06fba16e)                                  | 4.1.26.Final     |     3 |  🟥 9.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [netty-transport-4.1.32.Final.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-759c1150)                            | 4.1.32.Final     |     3 |  🟥 9.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [netty-transport-native-unix-common-4.1.32.Final.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-c5e35d28)         | 4.1.32.Final     |     3 |  🟥 9.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-5e793549)           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [start.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-db0263bb)                                                   | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-common-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-18919e30)                           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [http2-server-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-eef5143a)                           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [javax-websocket-server-impl-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-e15510b9)            | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jetty-server-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-6f98a8a7)                           | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [websocket-server-9.3.11.v20160721.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-89898e62)                       | 9.3.11.v20160721 |     3 |  🟥 9.8 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [flink-core-1.11.0.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-6d1292d3)                                       | 1.11.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-17519">CVE-2020-17519</a></p> |
| [force-shading-1.11.0.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-049069de)                                    | 1.11.0           |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-17519">CVE-2020-17519</a></p> |
| [jasmine-jquery-1.3.1.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-fff77047)                                     | 1.3.1            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-1.10.2.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-4175b71d)                                            | 1.10.2           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-1.7.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-747117d8)                                           | 1.7.min          |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-1.8.3.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-4f6570e2)                                         | 1.8.3.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-2.1.3.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-e249f75d)                                         | 2.1.3.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-2.1.4.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-11afe186)                                         | 2.1.4.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-3.1.0.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-5e926b9e)                                             | 3.1.0            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-3.1.0.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-eb48c054)                                         | 3.1.0.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-3.1.1.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-7961d09b)                                             | 3.1.1            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery-3.1.1.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-ae7e77ef)                                         | 3.1.1.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-a6bd10ba)                                                   | 1.8.3            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-f1114a2f)                                               | 1.11.1           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-f1d18aa5)                                               | 1.10.2           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jquery.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-3bc55390)                                               | 1.8.2            |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [vis.zip >> jquery.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-b73cf800)                                    | 1.11.1           |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [exem\_platformjs.jar (shaded: netty-buffer)](intermax_v5.3_202504.linux.tar_security-report.md#dep-b45f68a8)                 | 4.1.79.Final     |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [exem\_platformjs.jar (shaded: netty-common)](intermax_v5.3_202504.linux.tar_security-report.md#dep-b5378f9d)                 | 4.1.79.Final     |     1 |  🟧 7.5 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2023-44487">CVE-2023-44487</a></p> |
| [jquery-2.2.4.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-8b9dfd0d)                                         | 2.2.4.min        |     1 |     6.1 | <p>🔴<br><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-11023">CVE-2020-11023</a></p> |
| [jackson-databind-2.8.6.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-dc98b533)                                  | 2.8.6            |    26 | 🟥 10.0 | -                                                                                         |
| [jackson-databind-2.9.8.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-c9de1355)                                  | 2.9.8            |    14 |  🟥 9.8 | -                                                                                         |
| [h2-1.4.200.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-6a4c40f4)                                              | 1.4.200          |     3 |  🟥 9.8 | -                                                                                         |
| [h2-1.4.198.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-6a1a32a1)                                              | 1.4.198          |     3 |  🟥 9.8 | -                                                                                         |
| [zlib1.dll](intermax_v5.3_202504.linux.tar_security-report.md#dep-a0951561)                                                   | zlib1            |     3 |  🟥 9.8 | -                                                                                         |
| [postgresql-42.2.5.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-393b89d2)                                       | 42.2.5           |     2 |  🟥 9.8 | -                                                                                         |
| [h2-1.4.197.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-0059e803)                                              | 1.4.197          |     2 |  🟥 9.8 | -                                                                                         |
| [postgresql-42.2.21.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-b959f144)                                      | 42.2.21          |     2 |  🟥 9.8 | -                                                                                         |
| [postgresql-9.2-1002.jdbc4.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-e15e0807)                               | 9.2-1002-jdbc4   |     2 |  🟥 9.8 | -                                                                                         |
| [postgresql-9.4.1212.jre6.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-8c0065b5)                                | 9.4.1212.jre6    |     2 |  🟥 9.8 | -                                                                                         |
| [Chart.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-87367552)                                                    | 1.0.1-beta.4     |     1 |  🟥 9.8 | -                                                                                         |
| [Chart.min.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-66074109)                                                | 1.0.1-beta.4     |     1 |  🟥 9.8 | -                                                                                         |
| [flink-shaded-zookeeper-3-3.4.14-11.0.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-55b0849d)                    | 3.4.14-11.0      |     1 |  🟥 9.1 | -                                                                                         |
| [lodash.js](intermax_v5.3_202504.linux.tar_security-report.md#dep-22dd6476)                                                   | 1.0.1            |     1 |  🟥 9.1 | -                                                                                         |
| [postgresql-42.6.0.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-e9016fd5)                                       | 42.6.0           |     1 |  🟥 9.8 | -                                                                                         |
| [snakeyaml-1.18.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-297cb89b)                                          | 1.18             |     1 |  🟥 9.8 | -                                                                                         |
| [commons-fileupload-1.3.2.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-9b5bc4c4)                                | 1.3.2            |     1 |  🟥 9.8 | -                                                                                         |
| [htmlunit-core-js-2.23.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-00d5daf7)                                   | 2.23             |     1 |  🟥 9.8 | -                                                                                         |
| [mysql-connector-java-5.1.34-bin.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-bf4a1fe7)                         | 5.1.34           |     1 |  🟥 9.8 | -                                                                                         |
| [mysql-connector-java-5.1.42-bin.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-10065328)                         | 5.1.42           |     1 |  🟥 9.8 | -                                                                                         |
| [neko-htmlunit-2.24.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-d15acdd2)                                      | 2.24             |     1 |  🟥 9.8 | -                                                                                         |
| [xmlbeans-2.6.0.jar](intermax_v5.3_202504.linux.tar_security-report.md#dep-c959af6f)                                          | 2.6.0            |     1 |  🟥 9.1 | -                                                                                         |

## CRITICAL 취약점 및 CISA KEV 취약점 상세 (라이브러리별 카드)

#### jackson-databind-2.8.6.jar <a href="#dep-dc98b533" id="dep-dc98b533"></a>

* **Version:** 2.8.6
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/poot-printer/lib/jackson-databind-2.8.6.jar`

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

#### jackson-databind-2.9.8.jar <a href="#dep-c9de1355" id="dep-c9de1355"></a>

* **Version:** 2.9.8
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/DGServer_M/lib/jackson-databind-2.9.8.jar`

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

#### jetty-infinispan-9.3.8.v20160314.jar <a href="#dep-cb02a53d" id="dep-cb02a53d"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/jetty-infinispan-9.3.8.v20160314.jar`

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

#### cdi-core-9.3.8.v20160314.jar <a href="#dep-908b0b32" id="dep-908b0b32"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/cdi-core-9.3.8.v20160314.jar`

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

#### fcgi-server-9.3.8.v20160314.jar <a href="#dep-7fcd4153" id="dep-7fcd4153"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/fcgi/fcgi-server-9.3.8.v20160314.jar`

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

#### http2-common-9.3.8.v20160314.jar <a href="#dep-b3ef98f1" id="dep-b3ef98f1"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/http2/http2-common-9.3.8.v20160314.jar`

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

#### http2-server-9.3.8.v20160314.jar <a href="#dep-a3401c61" id="dep-a3401c61"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/http2/http2-server-9.3.8.v20160314.jar`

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

#### javax-websocket-server-impl-9.3.8.v20160314.jar <a href="#dep-6ee5d3ab" id="dep-6ee5d3ab"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/websocket/javax-websocket-server-impl-9.3.8.v20160314.jar`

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

#### jetty-infinispan-9.3.11.v20160721.jar <a href="#dep-60bb870a" id="dep-60bb870a"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/jetty-infinispan-9.3.11.v20160721.jar`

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

#### jetty-monitor-9.3.8.v20160314.jar <a href="#dep-072252d1" id="dep-072252d1"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/monitor/jetty-monitor-9.3.8.v20160314.jar`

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

#### jetty-server-9.3.8.v20160314.jar <a href="#dep-65a6f10b" id="dep-65a6f10b"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/jetty-server-9.3.8.v20160314.jar`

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

#### jetty-spring-9.3.8.v20160314.jar <a href="#dep-2a2231d3" id="dep-2a2231d3"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/spring/jetty-spring-9.3.8.v20160314.jar`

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

#### org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar <a href="#dep-b70e284c" id="dep-b70e284c"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.3.8.v20160314.jar`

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

#### websocket-server-9.3.8.v20160314.jar <a href="#dep-9de83804" id="dep-9de83804"></a>

* **Version:** 9.3.8.v20160314
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/websocket/websocket-server-9.3.8.v20160314.jar`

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

#### cdi-core-9.3.11.v20160721.jar <a href="#dep-28881e80" id="dep-28881e80"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/cdi-core-9.3.11.v20160721.jar`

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

#### eclipse-jetty-starters-util.jar <a href="#dep-be4d3170" id="dep-be4d3170"></a>

* **Version:** 3.9.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jar/eclipse-jetty-starters-util.jar`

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

#### fcgi-server-9.3.11.v20160721.jar <a href="#dep-6506f08e" id="dep-6506f08e"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/fcgi/fcgi-server-9.3.11.v20160721.jar`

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

#### h2-1.4.200.jar <a href="#dep-6a4c40f4" id="dep-6a4c40f4"></a>

* **Version:** 1.4.200
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/poot-printer/lib/h2-1.4.200.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2021-42392](https://nvd.nist.gov/vuln/detail/CVE-2021-42392) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2022-23221](https://nvd.nist.gov/vuln/detail/CVE-2022-23221) \[CRITICAL] (🟥 9.8) - [CWE-88](https://cwe.mitre.org/data/definitions/88.html)
* [CVE-2021-23463](https://nvd.nist.gov/vuln/detail/CVE-2021-23463) \[CRITICAL] (🟥 9.1) - [CWE-611](https://cwe.mitre.org/data/definitions/611.html)

</details>

#### jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar <a href="#dep-34ba73b0" id="dep-34ba73b0"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/jetty-gcloud-memcached-session-manager-9.3.11.v20160721.jar`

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

#### jetty-monitor-9.3.11.v20160721.jar <a href="#dep-1c8eb291" id="dep-1c8eb291"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/monitor/jetty-monitor-9.3.11.v20160721.jar`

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

#### jetty-spring-9.3.11.v20160721.jar <a href="#dep-e635524b" id="dep-e635524b"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/spring/jetty-spring-9.3.11.v20160721.jar`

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

#### netty-all-4.1.26.Final.jar <a href="#dep-06fba16e" id="dep-06fba16e"></a>

* **Version:** 4.1.26.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/DGServer_M/lib/netty-all-4.1.26.Final.jar`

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

#### netty-transport-4.1.32.Final.jar <a href="#dep-759c1150" id="dep-759c1150"></a>

* **Version:** 4.1.32.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/DGServer_M/lib/netty-transport-4.1.32.Final.jar`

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

#### netty-transport-native-unix-common-4.1.32.Final.jar <a href="#dep-c5e35d28" id="dep-c5e35d28"></a>

* **Version:** 4.1.32.Final
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/DGServer_S1/lib/netty-transport-native-unix-common-4.1.32.Final.jar`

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

#### org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar <a href="#dep-5e793549" id="dep-5e793549"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/lib/apache-jsp/org.eclipse.jetty.apache-jsp-9.3.11.v20160721.jar`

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

#### start.jar <a href="#dep-db0263bb" id="dep-db0263bb"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/bin/jetty/start.jar`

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

#### h2-1.4.198.jar <a href="#dep-6a1a32a1" id="dep-6a1a32a1"></a>

* **Version:** 1.4.198
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/h2-1.4.198.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2021-42392](https://nvd.nist.gov/vuln/detail/CVE-2021-42392) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2022-23221](https://nvd.nist.gov/vuln/detail/CVE-2022-23221) \[CRITICAL] (🟥 9.8) - [CWE-88](https://cwe.mitre.org/data/definitions/88.html)
* [CVE-2021-23463](https://nvd.nist.gov/vuln/detail/CVE-2021-23463) \[CRITICAL] (🟥 9.1) - [CWE-611](https://cwe.mitre.org/data/definitions/611.html)

</details>

#### http2-common-9.3.11.v20160721.jar <a href="#dep-18919e30" id="dep-18919e30"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/http2-common-9.3.11.v20160721.jar`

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

#### http2-server-9.3.11.v20160721.jar <a href="#dep-eef5143a" id="dep-eef5143a"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/http2-server-9.3.11.v20160721.jar`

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

#### javax-websocket-server-impl-9.3.11.v20160721.jar <a href="#dep-e15510b9" id="dep-e15510b9"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/javax-websocket-server-impl-9.3.11.v20160721.jar`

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

#### jetty-server-9.3.11.v20160721.jar <a href="#dep-6f98a8a7" id="dep-6f98a8a7"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/jetty-server-9.3.11.v20160721.jar`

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

#### websocket-server-9.3.11.v20160721.jar <a href="#dep-89898e62" id="dep-89898e62"></a>

* **Version:** 9.3.11.v20160721
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/websocket-server-9.3.11.v20160721.jar`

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

#### zlib1.dll <a href="#dep-a0951561" id="dep-a0951561"></a>

* **Version:** zlib1
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/utils/win/zlib1.dll`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (3)</summary>

* [CVE-2002-0059](https://nvd.nist.gov/vuln/detail/CVE-2002-0059) \[CRITICAL] (🟥 9.8) - [CWE-415](https://cwe.mitre.org/data/definitions/415.html)
* [CVE-2022-37434](https://nvd.nist.gov/vuln/detail/CVE-2022-37434) \[CRITICAL] (🟥 9.8) - [CWE-787](https://cwe.mitre.org/data/definitions/787.html)
* [CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853) \[CRITICAL] (🟥 9.8) - [CWE-190](https://cwe.mitre.org/data/definitions/190.html)

</details>

#### postgresql-42.2.5.jar <a href="#dep-393b89d2" id="dep-393b89d2"></a>

* **Version:** 42.2.5
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/poot-printer/lib/postgresql-42.2.5.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2022-21724](https://nvd.nist.gov/vuln/detail/CVE-2022-21724) \[CRITICAL] (🟥 9.8) - [CWE-665](https://cwe.mitre.org/data/definitions/665.html)
* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### h2-1.4.197.jar <a href="#dep-0059e803" id="dep-0059e803"></a>

* **Version:** 1.4.197
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/JDBC/h2-1.4.197.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2021-42392](https://nvd.nist.gov/vuln/detail/CVE-2021-42392) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
* [CVE-2022-23221](https://nvd.nist.gov/vuln/detail/CVE-2022-23221) \[CRITICAL] (🟥 9.8) - [CWE-88](https://cwe.mitre.org/data/definitions/88.html)

</details>

#### postgresql-42.2.21.jar <a href="#dep-b959f144" id="dep-b959f144"></a>

* **Version:** 42.2.21
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/postgresql-42.2.21.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2022-21724](https://nvd.nist.gov/vuln/detail/CVE-2022-21724) \[CRITICAL] (🟥 9.8) - [CWE-665](https://cwe.mitre.org/data/definitions/665.html)
* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### postgresql-9.2-1002.jdbc4.jar <a href="#dep-e15e0807" id="dep-e15e0807"></a>

* **Version:** 9.2-1002-jdbc4
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/JDBC/postgresql-9.2-1002.jdbc4.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2019-10211](https://nvd.nist.gov/vuln/detail/CVE-2019-10211) \[CRITICAL] (🟥 9.8) - [CWE-94](https://cwe.mitre.org/data/definitions/94.html)
* [CVE-2018-1115](https://nvd.nist.gov/vuln/detail/CVE-2018-1115) \[CRITICAL] (🟥 9.1) - [CWE-732](https://cwe.mitre.org/data/definitions/732.html)

</details>

#### postgresql-9.4.1212.jre6.jar <a href="#dep-8c0065b5" id="dep-8c0065b5"></a>

* **Version:** 9.4.1212.jre6
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/JDBC/postgresql-9.4.1212.jre6.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (2)</summary>

* [CVE-2022-21724](https://nvd.nist.gov/vuln/detail/CVE-2022-21724) \[CRITICAL] (🟥 9.8) - [CWE-665](https://cwe.mitre.org/data/definitions/665.html)
* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### Chart.js <a href="#dep-87367552" id="dep-87367552"></a>

* **Version:** 1.0.1-beta.4
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/chart.js-master/Chart.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-7746](https://nvd.nist.gov/vuln/detail/CVE-2020-7746) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### Chart.min.js <a href="#dep-66074109" id="dep-66074109"></a>

* **Version:** 1.0.1-beta.4
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/chart.js-master/Chart.min.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2020-7746](https://nvd.nist.gov/vuln/detail/CVE-2020-7746) \[CRITICAL] (🟥 9.8) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### flink-core-1.11.0.jar <a href="#dep-6d1292d3" id="dep-6d1292d3"></a>

* **Version:** 1.11.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/poot-printer/lib/flink-core-1.11.0.jar`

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

#### flink-shaded-zookeeper-3-3.4.14-11.0.jar <a href="#dep-55b0849d" id="dep-55b0849d"></a>

* **Version:** 3.4.14-11.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/poot-printer/lib/flink-shaded-zookeeper-3-3.4.14-11.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-44981](https://nvd.nist.gov/vuln/detail/CVE-2023-44981) \[CRITICAL] (🟥 9.1) - [CWE-639](https://cwe.mitre.org/data/definitions/639.html)

</details>

#### force-shading-1.11.0.jar <a href="#dep-049069de" id="dep-049069de"></a>

* **Version:** 1.11.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/poot-printer/lib/force-shading-1.11.0.jar`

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

#### jasmine-jquery-1.3.1.js <a href="#dep-fff77047" id="dep-fff77047"></a>

* **Version:** 1.3.1
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/manual/resources/bootstrap/libs/jasmine/jasmine-jquery-1.3.1.js`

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

#### jquery-1.10.2.js <a href="#dep-4175b71d" id="dep-4175b71d"></a>

* **Version:** 1.10.2
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/handsontable/lib/jquery-1.10.2.js`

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

#### jquery-1.7.min.js <a href="#dep-747117d8" id="dep-747117d8"></a>

* **Version:** 1.7.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/jquery-1.7.min.js`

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

#### jquery-1.8.3.min.js <a href="#dep-4f6570e2" id="dep-4f6570e2"></a>

* **Version:** 1.8.3.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/manual/resources/bootstrap/libs/jquery/jquery-1.8.3.min.js`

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

#### jquery-2.1.3.min.js <a href="#dep-e249f75d" id="dep-e249f75d"></a>

* **Version:** 2.1.3.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/jquery-2.1.3.min.js`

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

#### jquery-2.1.4.min.js <a href="#dep-11afe186" id="dep-11afe186"></a>

* **Version:** 2.1.4.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/jquery-2.1.4.min.js`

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

#### jquery-3.1.0.js <a href="#dep-5e926b9e" id="dep-5e926b9e"></a>

* **Version:** 3.1.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/manual/resources/bootstrap/libs/jquery/jquery-3.1.0.js`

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

#### jquery-3.1.0.min.js <a href="#dep-eb48c054" id="dep-eb48c054"></a>

* **Version:** 3.1.0.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/manual/resources/bootstrap/libs/jquery/jquery-3.1.0.min.js`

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

#### jquery-3.1.1.js <a href="#dep-7961d09b" id="dep-7961d09b"></a>

* **Version:** 3.1.1
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/utils/dashboard/lib/jquery-3.1.1.js`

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

#### jquery-3.1.1.min.js <a href="#dep-ae7e77ef" id="dep-ae7e77ef"></a>

* **Version:** 3.1.1.min
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/manual/resources/bootstrap/libs/jquery/jquery-3.1.1.min.js`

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

#### jquery.js <a href="#dep-a6bd10ba" id="dep-a6bd10ba"></a>

* **Version:** 1.8.3
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/utils/dashboard/lib/jquery.js`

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

#### jquery.min.js <a href="#dep-f1114a2f" id="dep-f1114a2f"></a>

* **Version:** 1.11.1
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/extjs/timeline/vis/docs/js/jquery.min.js`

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

#### jquery.min.js <a href="#dep-f1d18aa5" id="dep-f1d18aa5"></a>

* **Version:** 1.10.2
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/handsontable/lib/jquery.min.js`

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

#### jquery.min.js <a href="#dep-3bc55390" id="dep-3bc55390"></a>

* **Version:** 1.8.2
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/handsontable/src/3rdparty/walkontable/test/jasmine/lib/jquery.min.js`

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

#### lodash.js <a href="#dep-22dd6476" id="dep-22dd6476"></a>

* **Version:** 1.0.1
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/lib/handsontable/test/performance/lib/benchmark.js/lodash.js`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2019-10744](https://nvd.nist.gov/vuln/detail/CVE-2019-10744) \[CRITICAL] (🟥 9.1) - [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html)

</details>

#### postgresql-42.6.0.jar <a href="#dep-e9016fd5" id="dep-e9016fd5"></a>

* **Version:** 42.6.0
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/DGServer_M/lib/postgresql-42.6.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2024-1597](https://nvd.nist.gov/vuln/detail/CVE-2024-1597) \[CRITICAL] (🟥 9.8) - [CWE-89](https://cwe.mitre.org/data/definitions/89.html)

</details>

#### snakeyaml-1.18.jar <a href="#dep-297cb89b" id="dep-297cb89b"></a>

* **Version:** 1.18
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/poot-printer/lib/snakeyaml-1.18.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2022-1471](https://nvd.nist.gov/vuln/detail/CVE-2022-1471) \[CRITICAL] (🟥 9.8) - [CWE-502](https://cwe.mitre.org/data/definitions/502.html)

</details>

#### vis.zip >> jquery.min.js <a href="#dep-b73cf800" id="dep-b73cf800"></a>

* **Version:** 1.11.1
* **File Path:** `/home/maxgauge/exem_files/InterMax/InterMax_5.3/InterMax_v5.3_202504.linux.tar.gz/InterMax_v5.3_202504.linux.tar/intermax_v53/PlatformJS/svc/www/intermax/extjs/timeline/vis.zip/docs/js/jquery.min.js`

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

#### commons-fileupload-1.3.2.jar <a href="#dep-9b5bc4c4" id="dep-9b5bc4c4"></a>

* **Version:** 1.3.2
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/commons-fileupload-1.3.2.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2016-1000031](https://nvd.nist.gov/vuln/detail/CVE-2016-1000031) \[CRITICAL] (🟥 9.8) - [CWE-284](https://cwe.mitre.org/data/definitions/284.html)

</details>

#### exem\_platformjs.jar (shaded: netty-buffer) <a href="#dep-b45f68a8" id="dep-b45f68a8"></a>

* **Version:** 4.1.79.Final
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/exem_platformjs.jar/META-INF/maven/io.netty/netty-buffer/pom.xml`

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

#### exem\_platformjs.jar (shaded: netty-common) <a href="#dep-b5378f9d" id="dep-b5378f9d"></a>

* **Version:** 4.1.79.Final
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/exem_platformjs.jar/META-INF/maven/io.netty/netty-common/pom.xml`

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

#### htmlunit-core-js-2.23.jar <a href="#dep-00d5daf7" id="dep-00d5daf7"></a>

* **Version:** 2.23
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/htmlunit-core-js-2.23.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-26119](https://nvd.nist.gov/vuln/detail/CVE-2023-26119) \[CRITICAL] (🟥 9.8) - [CWE-94](https://cwe.mitre.org/data/definitions/94.html)

</details>

#### jquery-2.2.4.min.js <a href="#dep-8b9dfd0d" id="dep-8b9dfd0d"></a>

* **Version:** 2.2.4.min
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/utils/jquery-2.2.4.min.js`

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

#### mysql-connector-java-5.1.34-bin.jar <a href="#dep-bf4a1fe7" id="dep-bf4a1fe7"></a>

* **Version:** 5.1.34
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/mysql-connector-java-5.1.34-bin.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-3711](https://nvd.nist.gov/vuln/detail/CVE-2021-3711) \[CRITICAL] (🟥 9.8) - [CWE-120](https://cwe.mitre.org/data/definitions/120.html)

</details>

#### mysql-connector-java-5.1.42-bin.jar <a href="#dep-10065328" id="dep-10065328"></a>

* **Version:** 5.1.42
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/mysql-connector-java-5.1.42-bin.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-3711](https://nvd.nist.gov/vuln/detail/CVE-2021-3711) \[CRITICAL] (🟥 9.8) - [CWE-120](https://cwe.mitre.org/data/definitions/120.html)

</details>

#### neko-htmlunit-2.24.jar <a href="#dep-d15acdd2" id="dep-d15acdd2"></a>

* **Version:** 2.24
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/neko-htmlunit-2.24.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2023-26119](https://nvd.nist.gov/vuln/detail/CVE-2023-26119) \[CRITICAL] (🟥 9.8) - [CWE-94](https://cwe.mitre.org/data/definitions/94.html)

</details>

#### xmlbeans-2.6.0.jar <a href="#dep-c959af6f" id="dep-c959af6f"></a>

* **Version:** 2.6.0
* **File Path:** `/tmp/dctemp8bdfa722-3b43-4c13-b5ba-8b2c076e47cd/check12733550049090591109tmp/2/intermax_v53/PlatformJS/svc/www/WEB-INF/lib/xmlbeans-2.6.0.jar`

<details>

<summary>Critical 및 CISA KEV Vulnerabilities (1)</summary>

* [CVE-2021-23926](https://nvd.nist.gov/vuln/detail/CVE-2021-23926) \[CRITICAL] (🟥 9.1) - [CWE-776](https://cwe.mitre.org/data/definitions/776.html)

</details>
