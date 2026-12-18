# gaonmoa-mcp

한국 생활·실무 계산 도구를 MCP(원격, Streamable HTTP)로 제공합니다. 인증은 필요 없습니다.

- 엔드포인트: https://gaonmoa.com/api/mcp
- 안내 페이지: https://gaonmoa.com/api/
- OpenAPI: https://gaonmoa.com/api/openapi.json

## 도구 4종

| 도구 | 설명 |
|---|---|
| `pyeong` | 평과 제곱미터(㎡)를 양방향으로 변환합니다. |
| `business-days` | 두 날짜 사이의 평일 수, 또는 시작일 이후 N번째 영업일을 계산합니다. 시작일은 제외하고 종료일은 포함합니다. |
| `work-hours` | 출퇴근 시각 또는 일별 입력 시간에서 휴게시간을 빼고 근무시간을 합산합니다. 주 40시간 초과 계산은 입력 전체가 한 주라고 가정한 단순 계산입니다. |
| `compound-interest` | 원금, 연이율, 기간, 복리 주기와 선택 세율로 세전·세후 만기 금액과 이자를 계산합니다. |

## 사용 예시

MCP 클라이언트에 원격 서버로 등록합니다.

```json
{
  "mcpServers": {
    "gaonmoa": {
      "type": "http",
      "url": "https://gaonmoa.com/api/mcp"
    }
  }
}
```

## 참고 사항

- 계산 결과는 참고용이며 법적·세무적 효력이 없습니다. 최종 판단은 관할 기관이나 전문가에게 확인하세요.
- 응답에는 기준일(`as_of`)과 출처 정보가 포함됩니다.

## 라이선스

MIT
