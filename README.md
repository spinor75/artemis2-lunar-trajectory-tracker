# 아르테미스 2호 달 궤적 트래커

아르테미스 2호(Artemis II)의 달 자유귀환궤도(free-return trajectory)를 실시간 3D로 보여주는 단일 페이지 웹앱입니다. Three.js로 지구-달 시스템과 우주선의 궤적을 시각화하고, 재생/배속/타임라인 탐색 등의 컨트롤을 제공합니다.

## 실행 방법

별도 설치 없이 `index.html`을 브라우저로 열면 됩니다. Three.js와 OrbitControls는 CDN(cdnjs, jsdelivr)에서 로드하므로 인터넷 연결이 필요합니다.

```bash
open index.html   # macOS
# 또는 로컬 서버로 실행
python3 -m http.server 8000
```

## 주요 기능

- 지구-달 자유귀환궤도 시뮬레이션 (발사 → 근월점 통과 → 재진입)
- 재생/정지, 배속(1x~10000x), 타임라인 스크러빙
- 카메라 모드 전환 (자유 / 추적 / 상단뷰)
- 근월점 접근 경고 표시
- NASA JPL Horizons API를 통한 실시간 궤도 데이터 조회 (LIVE 데이터 버튼)

## 참고

- 궤적 데이터는 실제 임무 궤도를 단순화한 근사치이며, 교육/시각화 목적입니다.
