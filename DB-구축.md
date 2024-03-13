# 🚧 문제 상황
경기 일정, 경기에 출전하는 팀, 출전 선수 명단에 대한 데이터 필요
# 💡 해결 전략
[leaguepedia](https://lol.fandom.com/wiki/Help:Leaguepedia_API)에서 제공하는 api를 사용하여 필요한 데이터가 포함된 테이블 전체를 엑셀 파일에 저장 후 데이터 정규화를 거쳐 DB 구축
# 🛠️ 해결 방법
(예시. 팀)
## 1. 이번 시즌 게임에 출전하는 팀 명단

```python
#LCK/2024 Season/Spring Season 에 참가하는 팀 가져오기(팀 명, 로스터, 역할, 경기)
from mwrogue.esports_client import EsportsClient
import pandas as pd

site = EsportsClient("lol")

season = "LCK/2024 Season/Spring Season"
response = site.cargo_client.query(
    tables="TournamentRosters",
    fields="Team, RosterLinks, Roles, Tournament, PageAndTeam, UniqueLine",
    where='OverviewPage="%s"' % season
)

df = pd.DataFrame(response)

with pd.ExcelWriter("lol_data.xlsx", mode='a', if_sheet_exists='overlay') as writer:
    df.to_excel(writer, index=False, sheet_name='Team')
```