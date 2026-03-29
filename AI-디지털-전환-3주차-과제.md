# 2 포켓몬 타입 분류 AI 만들기
<img width="1366" height="1120" alt="image" src="https://github.com/user-attachments/assets/0b64be56-09a1-4477-bdbb-17ab7b612afa" />
<img width="1351" height="1129" alt="image" src="https://github.com/user-attachments/assets/0a1cc02f-fa02-4cd7-ae84-cc0170bc36d6" />

AI가 타입을 어떻게 구분했을까?

색상 및 형태 추출: 각 타입(불, 물, 풀)에 등록된 이미지들의 색상 패턴과 특징을 수치화하여 학습한다.

패턴 매칭: 새로운 이미지가 입력되면, 학습된 데이터 중 어느 그룹의 특징과 가장 유사한지 수학적으로 대조한다.

확률 출력: 현재 결과에서 풀 타입 99%가 나온 이유는 야나키의 초록 몸이나 특정 시각적 요소가 모델 기준에서 풀 타입 포켓몬들의 특징과 가장 비슷하다고 판단했기 때문이다.

# activity 3 과일 분류 AI 만들기

