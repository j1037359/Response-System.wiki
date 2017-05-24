# 대구대 학사 민원 자동 응답 시스템

>음성인식과 음성합성을 통한 자동 응답 시스템을 구현.

## 언어 및 라이브러리 :
* Python 2.7 또는 2.6
* SpeechRecognition 라이브러리 (pip install SpeechRecognition)
* KoNLP 라이브러리
* gTTS 라이브러리
## 음성인식
>SpeechRecognition의 Google Cloud Speech API를 이용

## 유사도 계산
>scikit-learn에서 제공하는 코사인 유사도를 분석을 통해 사용자의 질의와 가장 유사한 질의를 선택

## 음성합성
>gTTS를 이용하여 사용자의 질의에 해당하는 답변을 mp3파일로 생성하여 사용자에게 출력
