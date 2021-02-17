## 0. 현황 / 진행사항
- 0번 데이터셋들에 대한 설명은 현웅님의 nlp collections에서 가져온 한국어 데이터셋에 대한 설명입니다
- +번은 [다른](http://nlpprogress.com/english/question_answering.html#open-domain-question-answering) [사이트](https://parl.ai/docs/tasks.html#qa-tasks)에서 가져온 데이터셋 정보입니다 (나머지는 [papers with code](https://paperswithcode.com/datasets?mod=texts&task=question-answering))
- 번호가 매겨 있는 dataset들의 순서는 많이 사용된 순서(논문에 많이 인용된 순서)로 추정됩니다

## 1. QA Task 소개
Dialobot의 사용자가 사전에 문서들을 업로드 → 위키나 각 질문에서 주어지는 passage 느낌<br>
챗봇의 사용자가 query를 입력하면 해당 질문의 의도(Intent)와 필요한 요소들(Entity)를 추출<br>
→ 의도 및 요소를 기준으로 필요한 맥락 정보가 포함된 문서 retrieve<br>
→ 하지만 Dialobot의 사용자가 애초에 업로드한 문서가 적으면 아예 retrieval을 굳이 안해도 업로드한 문서를 하나의 긴 passage로 처리 or 각각의 문장이나 한두문장을 하나의 세그먼트나 맥락 정보라고 생각하면 각 상황에 맞는 세그먼트를 retrieval할 수 있는 방법 고안

## 2. QA Dataset
### dialobot task와 조금 더 유사하다고 판단되는 데이터셋
|   |ref|  Name   |                                  Description                                  |
|:-:|:-:|:-------:|:------------------------------------------------------------------------------|
|1|0|[KorQuAD 1.0](https://user-images.githubusercontent.com/38183241/106824070-5f655900-66c5-11eb-9561-e35c3888f844.png) | 대표적인 한국어 QA 데이터셋. SQuAD와 동일한 형식을 따름. 6만개 수준의 데이터셋.|
|2|0|[KorQuAD 2.0](https://user-images.githubusercontent.com/38183241/106820608-f975d300-66be-11eb-9ad1-66d0442e9371.png) | 대표적인 한국어 QA 데이터셋. HTML 태그, Table 등이 포함된 복잡한 입력이 있기도 하며 지문이 여러개인 Multi-hop 등 다양한 문제를 해결하기 위한 데이터셋.|
|3|0|[AIHub-MRC](https://www.aihub.or.kr/aidata/86)| 45만개 수준의 한국어 QA 데이터셋|
|4|0|[AIHub-Commonsense](https://www.aihub.or.kr/aidata/84)| 10만개 수준의 한국어 QA 데이터셋|
|5|+|[ARC](https://allenai.org/data/arc) | 다지선다 문제풀이 데이터셋|
|6|+|[Story Cloze Text](https://competitions.codalab.org/competitions/15333) | 지문과 두 개의 결말을 주고 어떤게 맞는지 결정|
|7|+|[SearchQA](https://arxiv.org/abs/1704.05179) | 카테고리, 검색결과, 질문과 정답 데이터셋|
|8|+|[SQuAD2](https://github.com/facebookresearch/ParlAI/tree/master/parlai/tasks/squad2) | 문단이 주어졌을 때 질문과 정답 데이터셋|
|9|1|[SQuAD](https://rajpurkar.github.io/SQuAD-explorer/) | 위키피디아에서 생성된 질문과 정답들<br> 정답은 주어진 지문 안에서 span으로 찾음|
|10|2|[GLUE](https://paperswithcode.com/dataset/glue) | 내용 추가하기…|
|11|3|[MS MARCO](https://microsoft.github.io/msmarco/) | Bing 질문과 사람이 작성한 정답 데이터셋|
|12|4|[TriviaQA](http://nlp.cs.washington.edu/triviaqa/) | 위키피디아에서 수집한 텍스트 기반 질의응답 데이터셋|
|13|6|[NewsQA](https://www.microsoft.com/en-us/research/project/newsqa-dataset/) | CNN 뉴스 관련 MRC 데이터셋<br> 정답이 없는 경우도 있음|
|14|7|[RACE](https://www.cs.cmu.edu/~glai1/data/race/) | 영어 독해 데이터셋<br> 지문과 질문이 주어지는 사지선다 데이터셋|
|15|8|[HotpotQA](https://hotpotqa.github.io/) | 영문 위키피디아에서 수집한 데이터셋<br> 지문의 여기 저기에서 정보를 수집|
|16|9|[bAbI](https://research.fb.com/downloads/babi/) | 질문, 정답, 사실들이 주어진 데이터셋|
|17|10|[Natural Questions](https://ai.google.com/research/NaturalQuestions) | 구글 및 위키 페이지에 관련된 질문과 이에 대한 long, short 대답 데이터셋|
|18|11|[MCTest](https://mattr1.github.io/mctest/) | 이야기 데이터가 주어졌을 때(한 문단보다 길 수 있음) 사지선다 형식으로 질문과 답 쌍 데이터셋| 
|19|12|[WikiQA](https://paperswithcode.com/dataset/wikiqa) | 위키피디아 기반 질문과 해당 위키 페이지 링크, 해당 페이지의 summary, 그리고 정답 span 데이터|
|20|13|[CoQA](https://stanfordnlp.github.io/coqa/) | 주어진 passage에 대한 질문, 대답, 그리고 그에 대한 근거 데이터셋|
|21|14|[SuperGLUE](https://paperswithcode.com/dataset/superglue) | GLUE와 유사하지만 GLUE보다 조금 더 어렵고 더 다양한 task를 커버하는 데이터셋|
|22|17|[NarrativeQA](https://paperswithcode.com/dataset/narrativeqa) | 위키 summary, 원문 link, 질문, 대답으로 이루어진 데이터셋|
|23|20|[CommonsenseQA](https://paperswithcode.com/dataset/commonsenseqa) | AMT로 생성한 상식 문제 데이터셋|
|24|21|[DROP](https://paperswithcode.com/dataset/drop) | 위키피디아에서 수집한 passage와 질문, 그에 대한 답 데이터셋|
|25|22|[SimpleQuestions](https://paperswithcode.com/dataset/simplequestions) | knowledge base이지만 factoid 질의응답 데이터셋이라 일단 추가함|
|26|23|[CBT](https://paperswithcode.com/dataset/cbt) | 구텐베르크 book corpus 사용, 여러 문장을 문맥정보로 제공하고 질문과 정답 후보, 정답 데이터셋|
|27|27|[ROCStories](https://paperswithcode.com/dataset/rocstories) | 짧은 이야기와 옳은 결말, 틀린 결말 데이터셋|
|28|28|[COPA](https://paperswithcode.com/dataset/copa) | open domain에서 인과 관계 추론 task를 위한 전제와 두 후보 정답 데이터셋|
|29|29|[QUASAR](https://paperswithcode.com/dataset/quasar-1) | QUASAR-S와 QUASAR-T로 구성된 데이터셋으로 S의 경우 빈칸을 채우는 task, T의 경우 문맥 데이터에서 질문에 대한 답을 찾는 task에 대한 데이터셋|
|30|30|[WinoGrande](https://paperswithcode.com/dataset/winogrande) | 대명사가 어떤 것을 가리키는지 찾는 task에 대한 데이터셋<br> 특정 단어(trigger word)가 다른 두개의 문장이 주어지고 동일한 대명사가 무엇을 가리키는지에 대한 선택지 및 정답 데이터셋|
|31|33|[MultiRC](https://paperswithcode.com/dataset/multirc) | passage가 여러 문장으로 주어지고 이에 대한 질문과 선지, 정답, 그리고 정답에 대한 이유 데이터셋|
|32|34|[WikiReading](https://paperswithcode.com/dataset/wikireading) | 비정형 위키 데이터에서 텍스트 값 예측<br> document, property, 정답 데이터셋|
|33|36|[BoolQ](https://paperswithcode.com/dataset/boolq) | 질문과 지문이 주어지면 이에 대한 예 아니오 답 데이터셋|
|34|37|[CosmosQA](https://paperswithcode.com/dataset/cosmosqa) | 상식 기반 독해 데이터셋<br> 지문, 질문, 사지선다 정답 주어짐|
|35|39|[SPIDER](https://paperswithcode.com/dataset/spider-1) | cross-domain text-to-sql 데이터셋|
|36|40|[MRQA 2019](https://paperswithcode.com/dataset/mrqa-2019) | 독해 데이터셋<br> SQuAD, NewsQA, TriviaQA, SearchQA, HotpotQA, NauralQuestions 데이터를 pooling한 데이터셋|
|37|41|[TrecQA](https://paperswithcode.com/dataset/trecqa) | Text retrieval conference Question Answering<br> 상식 질의응답 데이터셋|
|38|43|QUASAR-T | 29번 QUASAR에 포함되는 데이터셋|
|39|45|[Social IQA](https://paperswithcode.com/dataset/social-iqa) | Social Interaction QA<br> 사회적 상식을 테스팅하는 데이터셋으로 문장과 질문, 대답으로 구성|
|40|51|[ELI5](https://paperswithcode.com/dataset/eli5) | long-form 질의응답 데이터<br> 질문, 정답, 지문이 주어지는데 정답이 여러 문장으로 나올 수 있음|
|41|52|[decaNLP](https://paperswithcode.com/dataset/decanlp) | Natural Language Decathlon이라고 질의응답, 기계번역, 요약, 자연어 이해, 감성 분석 등 열가지 태스크에 대한 benchmark 데이터셋)
|42|55|[DREAM](https://paperswithcode.com/dataset/dream) | dialog가 지문으로 주어지고, 그에 대한 질문과 정답 데이터셋|
|43|56|[BookTest](https://arxiv.org/pdf/1610.00956.pdf) | 23번 CBT와 유사하지만 더 큰 데이터셋|
|44|57|[Who-did-what](https://paperswithcode.com/dataset/who-did-what) |  news corpus에서 데이터 수집<br> 같은 사건에 대한 두 개의 기사에서 한 기사는 맥락으로 사용하고 다른 한 기사는 질문 생성으로 사용한다<br> 지문, 질문, 선택지 데이터셋|
|45|58|[ShARC](https://paperswithcode.com/dataset/sharc) | 시나리오(맥락), 질문, 정답 데이터셋|
|46|64|[CODAH](https://paperswithcode.com/dataset/codah) | SWAG 형식의 상식 질의응답 데이터셋<br> description을 주고 문장을 주면 이어서 나올 선지를 선택하는 task|
|47|71|[SelQA](https://paperswithcode.com/dataset/selqa) | 영문 위키 데이터 기반으로 문장 단위 대답을 얻을 수 있는 질문 및 대답 데이터셋|
|48|73|[TACRED](https://paperswithcode.com/dataset/tacred) | RE 데이터셋, 크라우드 소싱<br> relation과 pos등의 정보가 태깅되어있음|
|49|75|QUASAR-S | 19번 QUASAR에 포함된 데이터셋|
|50|76|[ReClor](https://paperswithcode.com/dataset/reclor) | 문맥, 질문, 선지, 정답이 주어지는 graduate admission exam 데이터셋|
|51|77|[ReQA](https://paperswithcode.com/dataset/reqa) | Retrieval QA<br> 질문과 지문 주어지고 정답은 지문에 포함됨|
|52|82|[AmazonQA](https://paperswithcode.com/dataset/amazonqa) | Amazon dataset을 기반으로 review를 보고 질문에 대한 대답이 가능한지 가능하지 않은지 태깅해줌<br> 정답, 질문, 카테고리, 리뷰 등으로 구성|
|53|85|[ANTIQUE](https://paperswithcode.com/dataset/antique) | yahoo 등에서 사용자들이 실제로 한 non-factoid(where who why 이런 것들) 질의응답 데이터셋|
|54|91|[TweetQA](https://paperswithcode.com/dataset/tweetqa) | 기자들이 기사 작성을 위해 사용한 트윗들 수집, 사람들이 직접 질문과 답을 작성<br> 짧은 트윗과 질문, 그리고 절 단위 정답 데이터셋|
|55|94|[[Quizbowl](https://paperswithcode.com/dataset/quizbowl) | 질문이 포함된 지문이 여러 문장과, 이에 대한 정답 데이터셋|
|56|104|[ReviewQA](https://paperswithcode.com/dataset/reviewqa) | 호텔리뷰 질의응답 데이터셋|
|57|105|[subjQA](https://paperswithcode.com/dataset/subjqa) | 주관적인? subjective 질문과 리뷰, 정답 스팬이 하이라이트 되어있는 데이터셋<br> 책, 영화, 장보기, 전자기기, 여행 등 6개의 도메인 데이터로 구성|
|58|107|[MultiReQA](https://paperswithcode.com/dataset/multireqa) | retrieval 모델에 대한 데이터셋<br>  SQuAD데이터같은 데이터셋에서 answer sentence를 retrieve하는 task|
|59|108|[OPIEC](https://paperswithcode.com/dataset/opiec) | 영문 위키에서 가져온 ie 데이터셋, pos, ner등 각종 태깅이 되어있다|
|60|109|[ProtoQA](https://paperswithcode.com/dataset/protoqa) | FAMILY-FEUD라는 쇼를 기반으로 하는 상식 질의응답 데이터셋|
|61|110|[QReCC](https://paperswithcode.com/dataset/qrecc) | 질의응답 데이터셋인데, 문맥에 구애받지 않도록 쿼리를 재작성한 데이터셋|
|62|113|[WikiSuggest](https://paperswithcode.com/dataset/wikisuggest) | 구글 suggest api를 사용해서 질문 수집, 질문, 정답, 위키 지문 데이터셋|
|63|114|[Dialog-based Language Learning dataset](https://paperswithcode.com/dataset/dialog-based-language-learning-dataset) | 모델이 학생처럼 학습할 수 있게, 질문하면 대답을 주고, 대답이 맞으면 보상을 주는 형식으로 (기본 정보나 질의응답에는 0, 정답이면 1을 태깅)|
|64|124|[WikiHowQA](https://paperswithcode.com/dataset/wikihowqa) | answer selection 및 summarization task를 한 번에 학습할 수 있는 질의응답 데이터셋|

### Cross-lingual / multilingual dataset
|   |ref|  Name   |                                  Description                                  |
|:-:|:-:|:-------:|:------------------------------------------------------------------------------|
|1|+|[DuReader](https://ai.baidu.com/broad/subordinate?dataset=dureader) | 중국어 MRC 데이터셋|
|2|+|[C3](https://dataset.org/c3/) | 중국어 다지선다 데이터셋|
|3|32|[MLQA](https://paperswithcode.com/dataset/mlqa) | 영어, 아라비아어, 독일어, 스페인어, 힌디어, 베트남어, 중국어 간체에 대해서 동일한 qa dataset이 평균적으로 4가지 다른 언어로 존재|
|4|44|[TyDi QA](https://paperswithcode.com/dataset/tydi-qa) | 11가지 언어 데이터셋|
|5|49|[DRCD](https://paperswithcode.com/dataset/drcd) | 오픈도메인 독해 데이터셋, 중국어와 영어가 parallel하게 주어짐|
|6|50|[XQuAD](https://paperswithcode.com/dataset/xquad) | 스페인어, 독일어, 그리스어, 러시아어, 터키어, 아라비아어, 베트남어, 태국어, 중국어, 힌디어에 대한 질의응답 데이터셋으로 문맥 지문과 정답 span, 그리고 질문 데이터로 구성됨|
|7|62|[XQA](https://paperswithcode.com/dataset/xqa) | 영어, 중국어, 프랑스어, 독일어, 폴란드어, 포르투갈어, 러시아어, 타밀어, 우크라니아어 총 9개 언어로 구성된 질의응답 데이터셋|
|8|74|[Wikiconv](https://paperswithcode.com/dataset/wikiconv) | Wiki contributor 간의 대화 말뭉치<br> 영어, 독일어, 러시아어, 중국어, 그리스어 지원|
|9|79|[FQuAD](https://paperswithcode.com/dataset/fquad) | 프랑스어 독해 데이터셋|
|10|89|[MKQA](https://paperswithcode.com/dataset/mkqa) | 영어, 아라비아어, 덴마크어, 독일어, 스페인어, 핀란드어, 프랑스어, 히브리어, 헝가리어, 이탈리아어, 일본어, 앙코르어, 한국어, 말레이시아어, 네덜란드어, 노르웨이어, 폴란드어, 포르투갈어, 러시아어, 스웨덴어, 태국어, 터키어, 베트남어, 중국어, 홍콩중국어, 간체중국어 총 26개 언어 질의응답 데이터셋|
|11|96|[XTREME](https://paperswithcode.com/dataset/xtreme) | 12 종류 언어와 9 task로 이루어진 multilingual transfer learning 데이터셋|
|12|106|[KLEJ](https://paperswithcode.com/dataset/klej) | 폴란드어 자연어 이해 task 데이터셋|
|13|121|[RELX](https://paperswithcode.com/dataset/relx) | 영어, 프랑스어, 독일어, 스페인어, 터키어로 구성된 관계 분류 데이터셋|
|14|125|[XOR-TYDI QA](https://paperswithcode.com/dataset/xor-tydi-qa) | TyDi QA 질문을 기반으로 생성한 데이터셋, TyDi QA보다 다루는 언어는 더 적음|

### 모든 데이터셋
|   |  Name   |                                  Description                                  |
|:-:|:-------:|:------------------------------------------------------------------------------|
|0|[KorQuAD 1.0](https://user-images.githubusercontent.com/38183241/106824070-5f655900-66c5-11eb-9561-e35c3888f844.png) | 대표적인 한국어 QA 데이터셋. SQuAD와 동일한 형식을 따름. 6만개 수준의 데이터셋.|
|0|[KorQuAD 2.0](https://user-images.githubusercontent.com/38183241/106820608-f975d300-66be-11eb-9ad1-66d0442e9371.png) | 대표적인 한국어 QA 데이터셋. HTML 태그, Table 등이 포함된 복잡한 입력이 있기도 하며 지문이 여러개인 Multi-hop 등 다양한 문제를 해결하기 위한 데이터셋.|
|0|[AIHub-MRC](https://www.aihub.or.kr/aidata/86)| 45만개 수준의 한국어 QA 데이터셋|
|0|[AIHub-Commonsense](https://www.aihub.or.kr/aidata/84)| 10만개 수준의 한국어 QA 데이터셋|
|+|ARC | AI2Reasoning Challenge<br> grade-school level, multiple-choice science questions<br> Challenge Set & Easy Set: Challenge Set: questions answered incorrectly by both a retrieval-based algorithm and a word co-occurrence algorithm|
|+|QAngaroo | WikiHop과 MedHop 데이터셋|
|+|Story Cloze Test |dataset for story understanding that provides systems with four sentence stories and two possible endings<br> 네 문장으로 이루어진 지문에 두개의 결말을 주고 어떤게 맞는 결말인지|
|+|SWAG |Situations With Adversarial Generations<br> grounded commonsense inference<br> video caption 주고 다음에 일어날 일  고르기|
|+|Recipe QA |multimodal comprehension of cooking recipes|
|+|DuReader |open-domain Chinese MRC dataset|
|+|SearchQA |full pipeline of general question-answering<br> question / answer / meta-data|
|+|AQuA |Algebraic word problem dataset|
|+|Movie Dialog QA |closed-domain QA dataset asking templated questions about movies based on Wikipedia|
|+|Movie Dialog Recommendations |questions asking for movie recommendations|
|+|MTurk WikiMovies |closed-domain QA asking MTurk-derived questions on movies based on Wikipedia|
|+|SQuAD2 |open-domain QA dataset answerable from given paragraph<br> 답을 주어진 문단에서 찾을 수 있는지 없는지 알 수 없음|
|+|C3 |multiple-choice answering dataset in Chinese|
|1|SQuAD | collection of qa pairs derived from wikipedia articles <br> correct answers of questions can be any sequence of tokens in the given text <br> questions and answers are produced by humans|
|2|GLUE | collection of 9 nlu tasks <br> single-sentence tasks (CoLA, SST-2)<br> paraphrasing task (MRPC, STS-B, QQP)<br> nli tasks (MNLI, QNLI, RTE, WNLI)|
|3|MS MARCO | 실제 Bing question과 사람이 작성한 answer dataset이었는데, question, nlg, passage ranking, keyphrase extraction, crawling, conversational search dataset이 추가됨|
|4|TriviaQA | wikipedia에서 수집한 text-based qa dataset<br> 문맥이 길고 정답이 지문 span prediction에서 직접 얻을 수 있지 않은 경우도 있기 때문에 기존의 SQuAD보다 challenging|
|5|ConceptNet | word와 phrases를 이어주는 knowledge graph<br> designed to represent the general knowledge|
|6|NewsQA | crowd-sourced mrc dataset of 120,000 qa pairs<br> CNN news articles<br> questions may be unanswerable|
|7|RACE | english reading comprehension dataset for middle school & high school<br> 지문 / 질문 / 답이 포함되어 있는 4개의 보기 / 답 |
|8|HotpotQA | 영문 위키피디아에서 수집한 qa dataset<br> crowd-sourced question<br> multi-hop question: 지문의 여기 저기에서 정보를 수집|
|9|bAbI | 20가지 task로 이루어진 데이터셋<br> question / answer / set of facts
|10|Natural Questions | google.com query와 그에 해당하는 wiki page 그에 해당하는 long, short answer<br> long & short answer 중 둘 다 비어있을 수도 있고, short answer만 비어있을 수도 있음|
|11|MCTest | stories & associated questions ( multiple-choice reading comprehension )<br> Open-domain machine comprehension|
|12|WikiQA | Wikipedia open-domain qa<br> set of question & sentence pairs on open-domain qa<br> Bing query logs / link to wiki page / wiki summary의 각 문장|
|13|CoQA | 주어진 passage에 대한 question & answer + evidence<br> 지문이 주어지고 각각의 input text에 대해 정답의 span 정보 데이터|
|14|SuperGLUE | GLUE와 유사하게 8개의 language understanding task<br> GLUE보다 더 어렵고, 더 다양한 task 제공|
|15|[QuAC](https://paperswithcode.com/dataset/quac) | 14K crowdsourced QA dialog, 98K qa pair<br> interactive dialog btw two crowd workers<br> hidden wiki text에 대해 최대한 많이 알기위한 자유로운 질문을 하는 학생<br> short spans from text로 질문에 대한 답을 제공하는 선생|
|16|CNN/Daily Mail | Cloze-style reading comprehension dataset<br> CNN & Daily Mail News data<br> Cloze-style : missing word has to be inferred<br> entity 처리가 된 passage / 엔티티 토큰으로 치환된 질문 / 해당되는 엔티티 토큰|
|17|NarrativeQA | Title / Question / Answer / Summary snippet / Story snippet|
|18|WebQuestions | google suggest api crawling question + AMTurk answers|
|19|Quara | quora.com question 기반 400k question pairs<br> binary value indicating whether two questions are paraphrase or not|
|20|[CommonsenseQA](https://paperswithcode.com/dataset/commonsenseqa) | Amazon Mechanical Turk로 생성한 상식 문제 데이터셋|
|21|DROP | 크라우드소스 데이터<br> wikipedia article에서 수집된 passage와 질문과 그에 대한 답|
|22|SimpleQuestions | factoid qa dataset(what, which 등등의 질문)<br> Freebase knowledge base (약간 상식 문제 느낌)|
|23|CBT | Project Gutenberg의 book corpus 사용<br> 여러 문장을 context로 주고 query와 candidate, 그리고 answer 데이터|
|24|BioASQ | question / human-annotated answers / relevant contexts on biomedical dataset|
|25|CORD-19 | scholarly article about coronavirus |
|26|[ATOMIC](https://homes.cs.washington.edu/~msap/atomic/) | commonsense if-then reasoning|
|27|ROCStories | commonsense short(5-sent) stories<br> cloze test stories<br> endings collected by Mechanical Turk (right / wrong)<br> context와 그에 대한 옳은 결말과 틀린 결말 데이터셋|
|28|COPA | open-domain commonsense causal reasoning<br> premise + 2 alternatives, task: select alternative that is more plausible|
|29|QUASAR | QUASAR-S → fill-in-the-gaps questions collected from Stack Overflow<br> QUASAR-T → open-domain questions collected from various internet sources|
|30|WinoGrande | crowdsourcing, trigger word가 있음<br> 대명사가 어떤 것을 가리키는지 찾는 task|
|31|[WikiHop](https://paperswithcode.com/dataset/wikihop) | multi-hop qa dataset → document 여러개 거쳐서 답을 찾는 task<br> entities and relations / supporting documents are from WikiReading<br> 여러 candidate들이 주어지고 query와 뒷받침 문장 여러개가 주어지고 답이 주어짐|
|32|[MLQA](https://paperswithcode.com/dataset/mlqa) |cross-lingual question answering dataset ( English, Arabic, German, Spanish, Hindi, Vietnamese, Simplified Chinese)<br> 동일한 qa dataset을 여러 언어로(평균적으로 질의응답별 4가지 다른 언어로 존재)|
|33|MultiRC |short paragraphs, multi-sentence questions<br> paragraph의 여러 문장을 조합하면 답을 찾을 수 있는 task<br> 정답지의 갯수는 선제시X<br> 정답이 text의 span이라는 보장도 없다.<br> domain은 news, fiction, historical text 등 7 가지|
|34|WikiReading | task: predict textual values from unstructured knowledge base wiki data<br> Document / Property / Answer|
|35|e-SNLI | used for various goals, such as obtaining full sentence justifications of a model's decisions, improving universal sentence representations and transferring to out-of-domain NLI datasets<br> 전제, 가정, label이 주어지면 premise에서 중요하다고 생각되는 부분에 하이라이트, explanation 붙임|
|36|BoolQ | qa dataset for yes/no question<br> question / passage / answer(yes/no)|
|37|CosmosQA | commonsense-based reading comprehension<br> passage / question / multiple-choice +answer|
|38|Semantic Scholar | titles & abstract of scientific papers from 1985 to 2017|
|39|SPIDER | large-scale, cross-domain semantic parsing & text-to-SQL dataset|
|40|MRQA 2019 | dataset for evaluating generalization capability<br> context 주고 question 주고 answer<br> SQuAD, NewsQA, TriviaQA, SearchQA, HotpotQA, NaturalQuestions<br> out-of-domain → BioASQ, DROP, DuoRC, RACE, RelationExtraction, TextbookQA<br> 각각의 데이터를 본인들 형식으로 수정|
|41|[TrecQA](https://paperswithcode.com/dataset/trecqa) | Text Retrieval Conference Question Answering (TREC-8 ~ TREC-13)<br> Q: Who was Lincoln’s Secretary of State? / A: William Seward|
|42|InsuranceQA | question answering dataset for the insurance domain|
|43|QUASAR-T | 43013 open-domain trivia questions & their answers from various internet sources<br> answer → free-form spans of text, mostly noun phrases|
|44|[TyDi QA](https://paperswithcode.com/dataset/tydi-qa) | 11 typologically diverse languages<br> multilingual dataset|
|45|Social IQA | social common-sense intelligence<br> motivation, 다음에 일어날 일, emotional reaction 등을 추론하는 task<br> context / question / answer(multiple choice)|
|46|WikiMovies | question answering for movies content|
|47|ComplexWebQuestions | qa that require reasoning over multiple web snippets<br> interact with search engine / reading comprehensin task / semantic parsing task|
|48|DuoRC | pairs of movie plots / each pair reflects two versions of same movie<br> 답이 없는 경우도 있고, 주어진 지문 외의 지식으로 답을 해야하는 경우도 있음|
|49|DRCD | open domain traditional Chinese machine reading comprehension dataset<br> 중국어와 영어가 parallel로 passage, question, answer가 주어진다|
|50|XQuAD | benchmark dataset for evaluating cross-lingual question answering performance<br> Spanish, German, Greek, Russian, Turkish, Arabic, Vietnamese, Thai, Chinese, Hindi<br>  Context paragraph with answer spans / Questions|
|51|ELI5 | long-form question answering, part of Dodecadialogue<br> Question / Answer / Documents<br> Answer가 여러 문장|
|52|[decaNLP](http://decanlp.com) | Natural Language Decathlon(10종 경기) Benchmark<br> qa, mt, summarization, nli, sentiment analysis, semantic role labeling, zero-shot relation extraction, goal-oriented dialogue, sp, common-sense pronoun resolution|
|53|emrQA | 1M question-logical form / domain specific large-scale qa dataset<br> 데이터 생성을 logical form slot filling으로 한 것으로 보임<br> passage / question / answer|
|54|QASC | qa focus on sentence composition<br> 8-way multiple-choice grade(?) school science<br> 과학 문제 / 정답 / annotated facts|
|55|DREAM | multiple choice dialogue based reading comprehension examination dataset<br> collected from english-as-a-foreign-language examinations<br> dialogue / question / choices + answer|
|56|BookTest | CBT(Children’s Book Test, 23번 데이터셋)와 유사하지만 60배 큰 데이터셋|
|57|Who-did-What | news corpus에서 데이터 수집, CBT와 유사한 질문<br> 각각의 질문은 2개의 독립적인 기사(?) → 한 기사로는 맥락을 제공하고 동일한 사건에 대한 다른 기사로 query를 생성한다<br> Passage / Question / choices|
|58|[ShARC](https://paperswithcode.com/dataset/sharc) | Conversational qa dataset, text containing rules<br> Category / Questions+Answer / Scenario / %|
|59|CliCR | domain specific reading comprehension for cloze queries from clinical case reports|
|60|[BREAK](https://paperswithcode.com/dataset/break) | complex question을 이해할 수 있게 하는 데이터셋<br> Question Decomposition Meaning Representation이 주어진다|
|61|MathQA | AQuA dataset 개선<br> 질문 / 수식 스택 / argument 추가|
|62|XQA | 90K qa pairs in 9 languages for cross-lingual open-domain qa<br> multilingual dataset → language / question / answer|
|63|MetaQA | movie ontology based on WikiMovies dataset, 3-hop queries|
|64|[CODAH](https://paperswithcode.com/dataset/codah) | Common-sense qa in SWAG style<br> 사람들이 피드백을 기반으로 직접 생성<br> Description을 주고 문장을 주면 이어서 나올 선지를 선택|
|65|[PybMedQA](https://paperswithcode.com/dataset/pubmedqa) | yes/no/maybe로 대답할 수 있는 research question answer dataset<br> biomedical question answering dataset|
|66|[MedHop](https://paperswithcode.com/dataset/medhop) | WikiHop과 유사하게 PubMed에서 수집한 biomedical qa dataset|
|67|[CSQA](https://paperswithcode.com/dataset/csqa) | Complex Sequential QA<br> 1.6M turn으로 구성된 dialog dataset<br> 단일 튜플로 대답할 수 있는 질문들과는 달리 더 큰 subgraph가 필요한 질문들로 구성<br> Knowledge graph 사용|
|68|[CLOTH](https://paperswithcode.com/dataset/cloth) | Cloze test by teacher → 빈칸에 들어갈 단어 찾기, 4지선다<br> middle, high school level english language exam|
|69|[ComQA](https://paperswithcode.com/dataset/comqa) | Complex Factoid QA with Paraphrase Clusters<br> compositionality(합성성, 의미이론), temporal reasoning, comparison등의 task<br> WikiAnswers community QA platform에서 가져온 데이터<br>  -> 보통 search engine에서 답을 얻기 어려운 질문들도 포함되어있음|
|70|[QuaRel](https://paperswithcode.com/dataset/quarel) | crowdsource 데이터, multiple-choice story questions|
|71|[SelQA](https://paperswithcode.com/dataset/selqa) | crowdsource 데이터, sentence length answer drawn from 10 most prevalent topics in english wiki|
|72|CovidQA | kaggle covid-19 dataset|
|73|[TACRED](https://paperswithcode.com/dataset/tacred) | [dataset](https://raw.githubusercontent.com/yuhaozhang/tacred-relation/master/dataset/tacred/dev.json) <br> RE dataset, annotated by crowd workers<br> 각각의 type과 span이 tag로 달려있음|
|74|[WikiConv](https://paperswithcode.com/dataset/wikiconv) | history of conversations between contributors to Wikipedia<br> Eng, German, Russian, Chinese, Greek 지원|
|75|[QUASAR-S](https://paperswithcode.com/dataset/quasar-s) | QA by Search and Reading, Stack overflow<br> cloze-style queries on definitions of software entity tags on Stack overflow<br> 답은 정해진 4874 entity에서만 있음<br> Question / Answer / Context excerpt|
|76|[ReClor](https://paperswithcode.com/dataset/reclor) | logical reasoning questions of standardized graduate admission exam<br> Context / Question / Option / Answer|
|77|ReQA | Retrieval Question Answering, large set of document에서 답을 찾아오는 task<br> Question / Answer in context|
|78|WIQA | What-If QA<br> perturbation(섭동, 천체의 궤도에 영향을 미치는 인력)을 설명하는 dataset|
|79|FQuAD | French Native Reading Comprehension dataset on Wikipedia articles|
|80|[QuaRTz](https://paperswithcode.com/dataset/quartz) | Crowdsourced dataset of multiple-choice on open domain qualitative relationship (더 많고 더 적고 증가하고 줄어들고 등의 관계를 알아내는 것)<br> 각 질문은 405개의 background sentences와 paired|
|81|[Qulac](https://paperswithcode.com/dataset/qulac) | question for lack of clarity in open-domain information-seeking conversations<br> 모호한 질문이 들어왔을 때 좀 더 구체적으로 되묻는 데이터셋으로 추정|
|82|[AmazonQA](https://paperswithcode.com/dataset/amazonqa) | 923k questions, Amazon dataset을 기반으로 review를 보았을 때 각각의 질문이 대답 가능한지 가능하지 않은지 태깅해줌<br> answers / Question text / Category / review-snippets|
|83|ODSQA | open-domain spoken dataset in Chinese|
|84|[SciREX](https://paperswithcode.com/dataset/scirex) | document level IE dataset|
|85|[ANTIQUE](https://paperswithcode.com/dataset/antique) | 2626 open-domain non-factoid questions<br> yahoo 등에서 실제 유저들이 한 질문들로 구성|
|86|[GenericsKB](https://paperswithcode.com/dataset/genericskb) | generic sentences dataset → generic은 ai 시스템에서 knowledge source로 쓰임|
|87|[TechQA](https://paperswithcode.com/dataset/techqa) | domain-adaptation qa dataset for technical support domain<br> technical forum에서 사용자들이 한 질문들로 구성되어있음<br> IBM Developer, IBM Developer Works에서 가져옴|
|88|CCPE-M | user와 assistant 간의 영어 발화 데이터<br> two paid crowd workers using wizard-of-oz methodology|
|89|[MKQA](https://paperswithcode.com/dataset/mkqa) | Multilingual Knowledge QA<br> open-domain qa dataset, 26개 언어 지원 ( 한국어 포함 )|
|90|[Mathematics dataset](https://paperswithcode.com/dataset/mathematics) | 수학 질문 & 답 데이터셋, 문제에 수식이 포함되어 있는 경우도 있고 없는 경우도 있음|
|91|[TweetQA](https://paperswithcode.com/dataset/tweetqa) | journalist들이 뉴스 기사 작성을 위해 사용한 트윗들 수집<br> 인간 annotator들이 질문과 답을 작성, abstractive한 answer들 있음<br> task: read short tweet and question → output text phrase as answer|
|92|[CQASUMM](https://paperswithcode.com/dataset/cqasumm) | Community QA Summarization<br> 4.4 mil Yahoo!로 생성한 dataset|
|93|[FreebaseQA](https://paperswithcode.com/dataset/freebaseqa) | open-domain QA over Freebase knowledge graph, open-domain<br> trivia(Quiz) data를 Freebase에 맞게 고치고, human annotator가 verify|
|94|[Quizbowl](https://paperswithcode.com/dataset/quizbowl) | multiple sentences, clues arranged by difficulty, identify entity<br> 지문이 여러 문장으로 주어지고, 질문이 포함되어 있음, 다 읽고 정답 맞추는 형식|
|95|[X-WikiRE](https://paperswithcode.com/dataset/x-wikire) | multi-lingual relation extraction dataset<br> 독일어, 영어, 스페인어, 프랑스어, 이탈리아어 지원<br> ex. 아마존은 어디에 위치하는가 → context 보고 정답 맞추는 것|
|96|[XTREME](https://paperswithcode.com/dataset/xtreme) | Cross-lingual TRansfer Evaluation of Multilingual Encoder<br> multilingual transfer learning<br> 40 typologically diverse language spanning 12 language families|
|97|HeadQA |multi-choice qa, Spanish healthcare system 입사(?) 시험 data|
|98|PEYMA | NER dataset, document from 10 news websites|
|99|Almawave-SLU | Italian dataset for Spoken Language Understanding|
|100|COVID-Q | CoVID-19 questions|
|101|[ClarQ](https://paperswithcode.com/dataset/clarq) | Stackexchange에서 가져온 데이터|
|102|JEC-QA | Legal Question Answering dataset from 중국 국가 법 시험|
|103|[MATINF](https://paperswithcode.com/dataset/matinf) |Maternal and Infant dataset → 중국의 임신 육아 도메인 qa 데이터셋|
|104|[ReviewQA](https://paperswithcode.com/dataset/reviewqa) | 호텔 리뷰 qa dataset|
|105|SubjQA | subjective에 집중하는 qa dataset<br> books, movies, grocery, electronics, TripAdvisor 등 6개 도메인 데이터<br> question & review, span is highlighted as answer|
|106|KLEJ | 9 eval task for Polish language understanding task|
|107|[MultiReQA](https://paperswithcode.com/dataset/multireqa) | cross-domain eval for retrieval qa model<br> SearchQA, TriviaQA, TextbookQA 등의 데이터셋 포함, 몇몇은 테스트 데이터만 있음|
|108|[OPIEC](https://paperswithcode.com/dataset/opiec) | Open Information Extraction Corpus<br> English Wikipedia로 만든 Open Information Extraction corpus<br> Pos tag, NER tag 등의 태그가 달려있음|
|109|[ProtoQA](https://paperswithcode.com/dataset/protoqa) | common sense reasoning, FAMILY-FEUD라는 쇼에서 가져온 데이터, eval set은 크라우드 소싱|
|110|[QReCC](https://paperswithcode.com/dataset/qrecc) | 14k conversation w| 81K qa pairs<br> TREC CAsT, QuAC, Google Natural Question에서 가져온 데이터<br> context-independent하게 query를 rewrite|
|111|ScienceExamCER | 초중등 수준 과학 시험 데이터|
|112|Shmoop Corpus | 231 stories paired with detailed summary for each chapter<br> cloze task, abstractive summarization task등이 있음|
|113|[WikiSuggest](https://paperswithcode.com/dataset/wikisuggest) | 구글 suggest api를 사용해서 question 수집<br> google search가 위키에서 찾은 짧은 답을 가져오면 question / answer / wiki doc 생성<br> 정확한 답 없으면 prune|
|114|[Dialog-based Language Learning dataset](https://paperswithcode.com/dataset/dialog-based-language-learning-dataset) | 모델이 학생처럼 학습할 수 있게, 질문하면 대답을 주고, 대답이 맞으면 보상을 주는 형식으로 (기본 정보나 질의응답에는 0, 정답이면 1을 태깅)|
|115|MEDIQA-AnS | consumer health question  관련 question-driven summaries of answers|
|116|MeQSum | dataset for medical question summarization|
|117|MilkQA | dairy domain qa dataset, Portuguese|
|118|NQuAD | Nuclear Question Answering Dataset|
|119|NText | 8 mil word dataset in nuclear paper domain|
|120|[OTT-QA](https://paperswithcode.com/dataset/ott-qa) | Open Table-and-text QA dataset<br> table이나 text를 웹에서 가져다가 대답을 해야되는 형식<br> HybridQA dataset에서 re-annotate한 것|
|121|RELX | cross-lingual relation classification dataset in 영어, 프랑스어, 독일어, 스페인어, 터키어|
|122|[SCDE](https://paperswithcode.com/dataset/scde) | 중국 학교 영어시험에서 가져온 human-created sentence cloze dataset|
|123|[TupleInf Open IE Dataset](https://paperswithcode.com/dataset/tupleinf-open-ie-dataset) | Open IE tuples extracted from “Answering Complex Questions Using Open Information Extraction”|
|124|[WikiHowQA](https://paperswithcode.com/dataset/wikihowqa) | Community based qa dataset<br> Joint Learning of Answer Selection and Answer Summary Generation in Community Question Answering이라는 논문에서 제안|
|125|[XOR-TYDI QA](https://paperswithcode.com/dataset/xor-tydi-qa) | TyDi QA의 질문을 기반으로 생성한 cross-lingual dataset|


## 3. QA Model
- Query-Reduction Networks For Question Answering
	> - [paper](https://arxiv.org/pdf/1606.04582v6.pdf) 
	> - 여러가지 사실에 근거해서 질의응답을 해결할 수 있는 모델 제안
	> - RNN을 변형하여 단기, 장기 의존성을 모두 고려하여 여러 개의 사실을 가지고 문제를 해결하고, 기존의 질의를 더 압축한다
	> - bAbI QA and dialog task에서 sota를 찍음
- LUKE: Deep Contextualized Entity Representations with Entity-aware Self-attention
	> - [paperswithcode](https://paperswithcode.com/paper/luke-deep-contextualized-entity), [paper](https://arxiv.org/pdf/2010.01057v1.pdf), [code](https://github.com/studio-ousia/luke)
	> - bidirectional transformer를 사용해서 문맥 정보를 담고 있는 새로운 기학습된 표현법을 제안
	> - pretraining task로는 BERT와 유사한 masked language model 관련 task를 수행하는데, 위키에서 수집한 entity-annotated 코퍼스에서 랜덤하게 마스킹된 단어와 엔티티들을 학습
	> - entity-aware self-attention mechanism을 제안하는데, 어텐션을 계산할 때 token의 타입(단어, 엔티티)을 고려
	> - Open Entity, TACRED, CoNLL-2003, ReCoRD, SQuAD 1.1 등의 데이터셋에 대해 sota 찍음
- DEBERTA: Decoding-Enhanced BERT with Disentangled Attention
	> - [paperswithcode](https://paperswithcode.com/paper/deberta-decoding-enhanced-bert-with), [paper](https://arxiv.org/pdf/2006.03654v3.pdf ), [code](https://github.com/microsoft/DeBERTa)
	> - BERT와 RoBERTa 모델을 개선한 버전, 두가지 novel technique 제안
	> - disentangled attention mechanism: 각각의 단어를 두 개의 벡터를 가지고 표현하는데, 각각의 벡터는 내용과 위치 정보를 담는다
	> - enhanced masked decoder: decoding layer에서 절대적인 위치를 학습시키는데에 사용한다
	> - new virtual adversarial training method 제안
	> - MNLI, SQuAD, RACE에서 성능 향상을 보였고 SuperGLUE에서 사람보다 높은 성능을 냈다
- TANDA: Transfer and Adapt Pre-Trained Transformer Model for Answer Sentence Selection
	> - [paperswithcode](https://paperswithcode.com/paper/tanda-transfer-and-adapt-pre-trained), [paper](https://arxiv.org/pdf/1911.04118v2.pdf), [code](https://github.com/alexa/wqa_tanda)
	> - 기학습된 트랜스포머 모델을 자연어처리 태스크에 맞게 파인튜닝하는 새로운 방법인 TANDA를 제안
	> - 기학습된 모델을 large, high-quality dataset을 사용해서 general task로 transfer
	> - 두번째 파인튜닝 과정에서는 transferred model을 target domain에 맞춰줌
	> - WikiQA, TREC-QA에 sota
- Question Directed Graph Attention Network for Numerical Reasoning over Text
	> - [paperswithcode](https://paperswithcode.com/paper/question-directed-graph-attention-network-for), [paper](https://arxiv.org/pdf/2009.07448v1.pdf)
	> - 덧셈, 뺄셈, 정렬, 숫자 세기 등 mrc 문제를 해결할 때 수리적인 문제를 해결하는 것은 자연어 이해 능력과 수리적인 계산 능력을 모두 요구하기 때문에 어려운 task임
	> - 지문의 문맥과 질문을 다루기 위한 heterogeneous graph representation을 제안
	> - multi-step numerical graph reasoning 방법으로 DROP등의 데이터셋에서 매우 좋은 성능을 냄
- Multi-style Generative Reading Comprehension
	> - [paperswithcode](https://paperswithcode.com/paper/multi-style-generative-reading-comprehension), [paper](https://arxiv.org/pdf/1901.02262v2.pdf)
	> - generative reading comprehension은 텍스트로 주어진 근거들을 가지고 질문에 대답하는 독해능력과 생성 능력을 모두 필요로 함
	> - multi-style abstractive summarization model인 Masque 제안
	> - 기존의 RC 모델은 제공된 지문에서 정답 span을 찾아주는 방법이 대부분이었지만 해당 논문에서는 질문과 여러 지문들을 가지고 정답을 직접 생성하는 방법을 통해 더 다양한 answer style을 커버할 수 있음
	> - 기존의 연구들에서는 각 정답 유형에 따라 각각의 특정 모델을 만들었는데 해당 논문에서는 multi-style로 핛브을 해서 포함된 모든 유형에 대한 NLG 능력을 향상시킴
	> - MARCO 2.1의 QA task와 QA+NLG task와 NarrativeQA의 summary task에 대해 sota
- Learning Dense Representations of Phrases at Scale
	> - [paperswithcode](https://paperswithcode.com/paper/learning-dense-representations-of-phrases-at), [paper](https://arxiv.org/pdf/2012.12624v2.pdf), [code](https://github.com/jhyuklee/DensePhrases)
	> - open-domain qa는 추론 과정에서 phrase retrieval을 하는데, 현재의 phrase retrieval model은 sparse representation에 의존
	> - 해당 논문에서는 dense phrase representation을 제안
	> - query-agnostic phrase representation과 question generation, 그리고 distillation을 통해 학습하고, global normalization을 위한 novel negative-sampling 방법을 사용, 전이학습을 위한 query-side fine-tuning을 진행
	> - Natural Questions, WebQuestions, CuratedTrec, TriviaQA, SQuAD에서 sota
	> - two-slot filling task에 적용한 결과 공유
- SpanBERT: Improving Pre-training by Representing and Predicting Spans
	> - [paperswithcode](https://paperswithcode.com/paper/spanbert-improving-pre-training-by), [paper](https://arxiv.org/pdf/1907.10529v3.pdf), [code](https://github.com/facebookresearch/SpanBERT)
	> - 표현과 span 예측을 개선할 수 있는 pre-training method인 SpanBERT 제안
	> - BERT를 확장시키는데 1. 랜덤한 토큰이 아닌 연속적이고 랜덤한 span을 마스킹, 2. 각각의 토큰에 의존하지 않고 masked span의 내용을 예측하기 위한 span boundary representation 학습
	> - SQuAD 1.1, SQuAD 2.0 각각에 좋은 성능을 냈고, OntoNotes conference resolution task에서 sota, TACRED와 GLUE에서 성능 향상을 보임
- UnitedQA: A Hybrid Approach for Open Domain Question Answering
	> - [paperswithcode](https://paperswithcode.com/paper/unitedqa-a-hybrid-approach-for-open-domain), [paper](https://arxiv.org/pdf/2101.00178v1.pdf)
	> - 기존 오픈도메인 retrieval-reader 프레임워크는 extractive 또는 generative reader만 고려하는데, 해당 논문에서는 두 가지 모두를 고려하는 방법을 제안
	> - extractive과 generative reader을 모두 향상시키는 기술을 제안하는데, pretrained neural language model을 사용하고, 적절한 학습 방법을 사용하면 기존의 sota보다 성능이 훨씬 좋을 것이라는 생각에서 연구를 진행
	> - extractive와 generative reader 각각의 대답을 적절히 combine해서 단일모델을 outperform
	> - NaturalQuestions와 TriviaQA에서 각각 sota
- UnifiedQA: Crossing Format Boundaries With a Simple QA System
	> - [paperswithcode](https://paperswithcode.com/paper/unifiedqa-crossing-format-boundaries-with-a), [paper](https://arxiv.org/pdf/2005.00700v3.pdf), [code](https://github.com/allenai/unifiedqa)
	> - 기존의 qa 연구를 보면 extractive span selection, multiple choice 등등 각각 다양한 형태에 대해서 태스크를 학습을 시키는데 이런 제한이 오히려 인공적이고 어쩌면 불필요하다고 판단되어서 이런 것들을 모두 통합하는 단일 pre-trained QA model인 UnifiedQA를 제안함
	> - UNIFIEDQA는 4개의 포맷을 포괄하는 20개의 QA 데이터셋에 대해 잘 작동하고 각각의 데이터셋에 대해 학습한 8개의 다른 모델과 거의 비슷한 성능을 낸다
	> - 12개의 학습에 사용되지 않은 데이터셋과 형태에 대해서도 UNIFIEDQA는 좋은 성능을 보임
	> - 해당 모델을 특정한 모델에 대해 파인튜닝 했을 때 10 factoid 와 commonsense QA dataset에 대해 sota
- Densely Connected Attention Propagation for Reading Comprehension
	> - [paperswithcode](https://paperswithcode.com/paper/densely-connected-attention-propagation-for), [paper](https://arxiv.org/pdf/1811.04210v2.pdf), [code](https://github.com/vanzytay/NIPS2018_DECAPROP)
	> - RC를 위한 densely connected neural architecture인 DECAPROP을 제안
	> - 네트워크 내에서 각각의 레이어를 dense하게 연결함
	> - residual skip-connectors가 아닌 attention을 사용해서 학습시킴
	> - 위의 측면에서 Bidirectional Attention Connectors(BAC)라는 새로운 방법도 제안
	> - NewsQA, Quasar-T, SearchQA, NarrativeQA에 대해 sota
- Evidence Aggregation for answer Re-Ranking in Open-Domain Question Answering
	> - [paperswithcode](https://paperswithcode.com/paper/evidence-aggregation-for-answer-re-ranking-in), [paper](https://arxiv.org/pdf/1711.05116v2.pdf), [code](https://github.com/shuohangwang/mprc)
	> - open-domain questions: 1. 질문과 관련된 지문들 검색, 2. reading comprehension모델로 정답 추출
	> - 몇몇 질문들은 다양한 소스에서의 근거를 조합해야 해결이 가능
	> - 해당 논문에서는 다양한 지문을 통해 정답을 생성하는 두 개의 모델을 제안하는데, 각각의 모델은 answer reranking 접근법을 사용한다
	> - answer reranking이란 기존의 sota QA 모델들로 수집한 정답 후보들을 reorder하는 것
	> - strength-based re-ranking과 coverage-based re-ranking 방법 제안
	> - Quasar-T, SearchQA, open-domain ver TriviaQA에서 sota
- Reading Wikipedia to Answer Open-Domain Questions
	> - [paperswithcode](https://paperswithcode.com/paper/reading-wikipedia-to-answer-open-domain), [paper](https://arxiv.org/pdf/1704.00051v2.pdf), [code](https://github.com/facebookresearch/ParlAI)
	> - Open domain qa에 knowledge source로 Wikipedia를 사용해서 factoid question에 대한 정답을 Wikipedia article의 text span으로 해결하는 방법 제안
	> - document retrieval 기술과 machine comprehension of text 기술을 조합한 방법
	> - bigram hashing과 TF-IDF matching, multi-layer RNN 사용
	> - multitask learning을 사용해서 성능이 향상되었다
- SPARTA: Efficient Open-Domain Question Answering via Sparse Transformer Matching Retrieval
	> - [paperswithcode](https://paperswithcode.com/paper/sparta-efficient-open-domain-question), [paper](https://arxiv.org/pdf/2009.13013v1.pdf)
	> - neural ranking 모델들은 주로 dense vector nearest neighbor search 방식을 사용하지만 SPARTA는 sparse representation와 Inverted Index를 사용
	> - expensive approximate vector search가 필요하지 않고 scalable neural retrieval이 가능한 모델을 학습할 수 있다
	> - 이를 4개의 open domain qa task와 11개의 retrieval question answering task에 적용해보고, 영어와 중국어 데이터셋, SQuAD, NaturalQuestion, CMRC 등등에 대해서 sota