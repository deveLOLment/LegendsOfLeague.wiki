# 🚧 문제 상황
경기 일정, 경기에 출전하는 팀, 출전 선수 명단에 대한 데이터 필요
# 💡 해결 전략
[leaguepedia](https://lol.fandom.com/wiki/Help:Leaguepedia_API)에서 제공하는 api를 사용하여 필요한 데이터가 포함된 테이블 전체를 엑셀 파일에 저장 후 데이터 정규화를 거쳐 DB 구축
# 🛠️ 해결 방법
(예시. 팀)
## 1. 팀 데이터를 엑셀 파일에 저장

```python
#LCK/2024 Season/Spring Season 에 참가하는 팀 가져오기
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

## 2. 엑셀 파일에 저장된 팀 데이터 읽기

```java
...
 public List<Map<String, String>> readTeam(String filePath) throws Exception {
        List<Map<String, String>> teamData = new ArrayList<>();
        InputStream inputStream = new FileInputStream(filePath);
        Workbook workbook = WorkbookFactory.create(inputStream);

        Map<String, Integer> columnIndexMap = new HashMap<>();
        columnIndexMap.put("Team", 0);
        columnIndexMap.put("UniqueLine", 5);

        Sheet sheet = workbook.getSheet("Team");

        // 각 행 순회 (헤더를 건너뜀)
        for (int i = 1; i <= sheet.getLastRowNum(); i++) {
            Row row = sheet.getRow(i);

            Map<String, String> rowData = new HashMap<>();
            // 각 열 순회
            for (String columnName : columnIndexMap.keySet()) {
                int columnIndex = columnIndexMap.get(columnName);
                Cell cell = row.getCell(columnIndex);
                String cellValue = cell.getStringCellValue();
                rowData.put(columnName, cellValue);
            }
            teamData.add(rowData);
        }

        return teamData;
    }
...
```

## 3. 가져온 팀 데이터를 DB에 저장

```java
    ...
    @Transactional
    public void saveTeam(List<Map<String, String>> teams) {
        for (Map<String, String> team : teams) {
            Team entity = Team.toEntity(team);
            teamRepository.save(entity);
        }
    }
    ...
```