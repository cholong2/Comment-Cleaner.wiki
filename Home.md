### 👋 Welcome to the Comment-Cleaner wiki! 😄

✅ The main function of our application is filtering and analyzing emotions comments.

Filter abusive and advertising comments and provide an analytical indicator for creators through six classes of emotion analysis.

***
## 🎞 Demo video

[Demo Video](https://www.youtube.com/watch?v=Po8zf6jZySU)
 
***
## 💡 Motivation

Serious malicious comments in modern society <br>
New word surge

***
## 🎯 Target

  Creator, Viewer

## 🌟 Expectation Effectiveness 

  A clean YouTube environment can be created by custom filtering of slang and advertising comments. 
  Therefore, if you have felt uncomfortable with malicious comments before, you can use YouTube more pleasantly when you use our application.

  Solving YouTubers' Content Concerns --> Create Subscriber-Customized Content

## 📚 Data
  Korean Hate Speech Dataset https://github.com/kocohub/korean-hate-speech<br>
  Korean UnSmile Dataset https://github.com/smilegate-ai/korean_unsmile_dataset
<br>
  Single Conversation Dataset with Korean Sentiment Information
<br>

## 🧩 Architecture
<img width="649" alt="스크린샷 2021-12-14 오후 7 11 28" src="https://user-images.githubusercontent.com/73945188/145979498-79ff25f9-04c2-466b-a79c-c368bbce440b.png">

<br>


* Opinion Mining Architecture
<img width="627" alt="스크린샷 2021-12-14 오후 7 15 27" src="https://user-images.githubusercontent.com/73945188/145979506-9d20dd1e-9ace-4708-b3ab-0c7bac90e225.png">

<br>


* Hate Comments Detection Architecture
<img width="503" alt="스크린샷 2021-12-14 오후 7 16 22" src="https://user-images.githubusercontent.com/73945188/145979508-abf039c5-a455-47b0-9f6e-a1c4e4ea4b37.png">

<br>

## ⚒ Technology
* Hate Comments Detection : FastText + LSTM

* Opinion Mining : KoBERT

* Newly Coined Words : Soynlp


<br>

## 🖥 Implementation of Django Web Page 
* Hate Comments Detection 
![image](https://user-images.githubusercontent.com/73945188/145980019-94c1cb98-9d8b-4097-b172-eee7847ec44f.png)
![image](https://user-images.githubusercontent.com/73945188/145980039-fa390a29-42dd-4b6c-9fd8-8a4b6dd26fae.png)
![image](https://user-images.githubusercontent.com/73945188/145980049-46d9074c-6cec-4cfd-9267-cfeacb460137.png)
![image](https://user-images.githubusercontent.com/73945188/145980061-339dfd39-3feb-4460-a1ac-c6c7ade65f39.png)

* Newly Coined Words
Data collection 500 words
![image](https://user-images.githubusercontent.com/73945188/145981058-6dfd78e7-e131-492f-8045-c243a27ef16f.png)
Implementation
![image](https://user-images.githubusercontent.com/73945188/145981182-7e6fb08f-c20c-40ef-87de-dc0465680ed7.png)

* Features of the site
Sign in/ Sign up
![image](https://user-images.githubusercontent.com/73945188/145981808-263e64f2-abf3-4586-a984-017d6ec53096.png)
![image](https://user-images.githubusercontent.com/73945188/145981814-14308766-1946-40d5-80bb-dfdea6e8e2a1.png)
Adding Newly coined words 
![image](https://user-images.githubusercontent.com/73945188/145981836-7a1f521b-0878-4ee8-b778-60cc96520c91.png)
Sentence filtering
![image](https://user-images.githubusercontent.com/73945188/145981879-a62cd664-5719-438d-ae22-0c1c6ae050c3.png)

## ✔️ Reference 
1. 박제윤, 양기수, 박예원, 이문기, 이상원, 임수연, 조재훈, 임희석. 2020. 다중클래스 한국어 감성분석에서 클래스 불균형과 손실 스파이크 문제 해결을 위한 기법. 한국정보처리학회 학술대회논문집, 27(2): 507-511
2. 김택현 ( Taek-hyun Kim ) , 조단비 ( Dan-bi Cho ) , 이현영 ( Hyun-young Lee ) , 원혜진 ( Hye-jin Won ) , 강승식 ( Seung-shik Kang ). 2020. BERT 언어 모델을 이용한 감정 분석 시스템. 한국정보처리학회 학술대회논문집, 27(2): 975-977
3. 한재호, 김우정, 한경식. (2018). 인터넷 뉴스 댓글 기반의 다중 감정 분석 모델 개발 및 적용. 한국HCI학회 학술대회, 893-897.
4. 정민철, 이지현, 오하영. (2020). 앙상블 머신러닝 모델 기반 유튜브 스팸 댓글 탐지. 한국정보통신학회논문지, 24(5), 576-583. 
5. 조원익, 문지형. 2020. 한국어 혐오 표현 코퍼스 구축 방법론 연구: 온라인 악성 댓글에 나타나는 특성을 중심으로. 한국정보처리학회 학술대회논문집, 27(2): 298-303 
6. 감정을 분석하다-네이버 감정 분석 AI
7. 클린봇 2.0: 문맥을 이해하는 악성 댓글(단문) 탐지 AI - 네이버 클린봇 

***
## 📋 [Documentation](https://github.com/cholong2/Comment-Cleaner/files/8814247/3._PPT.pdf)

