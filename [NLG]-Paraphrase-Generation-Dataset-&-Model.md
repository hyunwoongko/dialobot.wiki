##  Paraphrase generation_study

목적

- 길이가 N인 문장 Q와 길이가 M인 문장 P가 있을 때 Q를 P로 바꿔쓸 수 있는지 없는지 판별

1. 검색 키워드

   - Paraphrase Generation

   - Paraphrase Identification

   - Semantic similarity

   - Sentence Rewriting

     

2. 논문

   - ```
     Pushing the Limits of Paraphrastic Sentence Embeddings with Millions of Machine Translations
     ```

     - [논문 링크](https://www.aclweb.org/anthology/P18-1042/)

수정중......



### 데이터셋

🏄‍♂️ 누르면 각 데이터셋으로 연결됩니다!

* ### [Opusparcus](https://metashare.csc.fi/repository/browse/opusparcus-open-subtitles-paraphrase-corpus-for-six-languages-version-10/f1691eae101a11e89605005056be118e0a75124c12034c889adce05e9be7b16d/)

  * 독일어, 영어, 필란드어, 불어, 러시아어, 스웨덴어 paraphrase 데이터셋
  * 영화와 TV show 자막으로 이루어진 OpenSubtitles 2016 corpus에서 추출된 데이터셋
  * 데이터셋은 training 백만개 정도의 문장 pair 으로 이루어져 있고 development, test은 천개정도의 문장 pair 로 이루어져있음 

* ### [Paranmt-50m](https://www.cs.cmu.edu/~jwieting/)

  * english - english pair로 이루어진 5천만개 데이터셋
  * 영어가 아닌 큰 규모의 데이터셋을 neural machine tranlslation을 이용하여 english-english pair로 변환 (Wieting et al. (2017) 방법 사용)

* ### [PAWS-X](https://github.com/google-research-datasets/paws/tree/master/pawsx)

  * 한국어를 포함한 영어, 불어, 스페인어, 독일어, 중국어, 일어 데이터셋 제공
  * 위키피디아와 Quora Quenstion Pairs(QQP) 데이터셋에 기초하고 있음.

* ### [Quora Question Pairs](https://www.quora.com/q/quoradata/First-Quora-Dataset-Release-Question-Pairs)

  * Quora에 올라오는 여러 질문은 사실상 비슷한 질문이기 때문에 좋은 Answer를 주기 위해서는 새롭게 생성된 질문이 원래의 질문과 같은 의미인지 즉, paraphrase 한 것 인지 판단하는 것이 중요하기 때문에 kaggle competition에 사용
  * 400,000개의 데이터셋 사용
  * 영어로만 제공

* ## [Parabank](http://decomp.io/data/)

  * 영어로만 이루어진 데이터셋으로 40억개의 문장으로 이루어진 데이터셋
  * paranmt의 방식대로 nmt를 사용하여 데이터 생성. 하지만 human judgement paranmt 보다 더 좋은 데이터셋임을 증명

