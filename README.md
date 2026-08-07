# Shineup

원작: [bbyakmyo/Shineup](https://github.com/bbyakmyo/Shineup) ([백묘](https://bbyakmyo.github.io/Shineup/))

이 저장소는 원작을 기반으로 AI 추천 로직을 수정한 포크입니다.

## 변경 사항

기존 `aiAnalyze()`의 추천 점수식은 단위가 섞인 튜닝된 휴리스틱이었고, 특히 레인보우 체인 이웃의 가치 평가 부호가 반대로 되어 있는 등 실제 최적 확률과 괴리가 있었습니다. 이를 정확한 동적 계획법(backward induction, 상태 = 열린 하트 비트마스크 × 게이지 × 버프) 기반 최적 정책 계산으로 교체했습니다. 파랑 하트의 무작위 색상 재배치처럼 원천적으로 정확히 풀 수 없는 부분은 몬테카를로 근사로 처리합니다. 자세한 내용은 `index.html`의 `DP Engine` 섹션 주석을 참고하세요.