# PvP Bot (NeoForge 1.21.1) v0.3

## 명령어 (OP 권한 필요)
```
/pvpbot spawn [난이도] [수] [킷] [이름]      나만 공격하는 연습 봇
/pvpbot all   [난이도] [수] [킷] [이름]      서바이벌/모험 모드 플레이어 모두를 공격하는 봇
/pvpbot team create <팀> [색]                팀 만들기 (바닐라 스코어보드 팀, 팀원끼리 friendly fire 꺼짐)
/pvpbot team join <팀> [대상]                팀 들어가기 (대상 생략 = 나)
/pvpbot team leave [대상] | delete <팀> | list
/pvpbot team spawn <팀> [난이도] [수] [킷] [이름]   팀 봇 소환
/pvpbot nick <이름>                          가장 가까운 봇(64블록 안) 닉네임 변경
/pvpbot skin [all] <스킨>                    스킨 변경
/pvpbot kit [all] <킷>                       킷 변경
/pvpbot clear                                모든 봇 제거
```
난이도: easy / normal / hard · 킷: none / iron / diamond / netherite / mace

## 팀
- 팀 봇은 **다른 팀의 플레이어/봇**을 자동으로 공격하고, **같은 팀 누군가가 때린 상대**와 **같은 팀을 때린 상대**를 적으로 인식해 같이 싸웁니다.
- 팀이 없는 플레이어는 건드리지 않지만, 팀원이나 봇을 때리면 적이 됩니다.
- 예) `/pvpbot team create red red` → `/pvpbot team join red` → `/pvpbot team spawn red hard 3 netherite`

## 킷 (물자)
| 킷 | 토템 | 거미줄 | 돌풍 |
|---|---|---|---|
| iron | 0 | 0 | 0 |
| diamond | 1 | 3 | 0 |
| netherite | 2 | 5 | 0 |
| mace (철퇴+네더라이트 검/도끼, 방패 없음) | 2 | 3 | 8 |

- 토템: 체력이 낮아지면(방패 킷) 또는 항상(철퇴 킷) 왼손에 들고, 터지면 다음 토템으로 교체.
- 거미줄: normal/hard가 상대 발밑에 설치, 10초 뒤 사라짐.
- 돌풍구+철퇴: normal/hard. 돌풍(시뮬레이션)으로 약 7블록 뛰어올라 떨어지며 철퇴 내려찍기(바닐라 낙하 피해 공식).

## 스킨
이름은 (1) `assets/pvpbot/textures/entity/skins/<이름>.png` 리소스팩 파일, (2) 기본 스킨 9종(steve, alex, ari, efe, kai, makena, noor, sunny, zuri), (3) 지금 서버에 접속 중인 플레이어 이름 순서로 찾습니다. 슬림(얇은 팔) 스킨은 팔 모양이 조금 어색할 수 있어요.

## 이번 버전 수정
- 이동 속도 버그 수정: 추격 중엔 느리다가 가까워지면 3~4배 빨라지던 문제(경로 이동과 스트레이프의 입력 세기 차이), 몸이 대상을 안 봐서 옆으로 이상하게 움직이던 문제, 벽/낭떠러지 옆에서 갑자기 앞으로 돌진하던 문제.
- 속도는 이제 플레이어 기준(걷기 0.1, 달리기 +30%)이고 hard가 5% 더 빠릅니다. netherite/mace 킷은 속도 포션을 마시는 게 원래 설계입니다.

## 빌드
GitHub에 올리면 Actions가 자동으로 빌드합니다. Artifacts의 `pvpbot-mod-jar`에서 `pvpbot-0.3.0.jar`을 받으세요.
