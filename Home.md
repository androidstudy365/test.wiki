
#### Alignment
  - 두개 이상의 배열사이에서 배열의 각 요소간의 매핑정보를 가진 객체
```python
  Alignment([(0,0),(1,1),(2,2),(3,3)])
```

#### AlignedSent
  - 문장(sentence)들 사이에서 단어(word)의 매핑정보를 가진 객체
```python
AlignedSent(
        ['Resumption', 'of', 'the', 'session'],
        ['Reprise', 'de', 'la', 'session'],
        Alignment([(0, 0), (1, 1), (2, 2), (3, 3)])
)
```

#### IBM Model 1
  - Alignment객체를 만들수 있는 corpus 로부터 각 단어간의 매핑 확률 정보를 계산하여 번역 (EM 알고리즘 적용)
```python
  from nltk import IBMModel1
  corpus = [
        AlignedSent(['the', 'house'], ['das', 'Haus']),
        AlignedSent(['the', 'book'], ['das', 'Buch']),
        AlignedSent(['a', 'book'], ['ein', 'Buch'])
  ]
  em_ibm1 = IBMModel1(corpus, 20)

  print(em_ibm1.translation_table['the']['das'])
```

#### IBM Model 평가방법
  - 정확률 : |A∩P| / |A| ( 정확한 alignment의 비율에 초점)
```python
als.precision([(0,0), (1,1), (2,2), (3,3)])
```
  - 재현율 : recall = |A∩S| / |S| ( 찾은 alignment의 비율에 초점)
```python
als.recall([(0,0), (3,3)])
```
  - 오차율(Alignment Error Rate) : 1 - (|A∩S| + |A∩P|) / (|A| + |S|)
```python
als.alignment_error_rate([(0,0), (1,1), (2,2), (3,3)])
```

#### 기계번역 과정 ( 정확한 자료 찾아볼까 생각중 )
  - 영어와 한국어의 기계번역이 이루어진다고 했을때 각 단어별로 한국어와 매핑되는 단어를 찾고 한국어 문장 구조순으로 재배열 하는 방식인듯. 이건 오래된 방식. 좀더 다른 세련된 방식이 있을듯함.(책/논문/구글링 귀찮음.)

----
#### 할수 있는 것
  - 기계번역 ( 자연어<->자연어 / 질의어 <-> 자연어 )

#### 서비스
  - 단어암기장 / 번역 힌트기 / 타로점 번역기 / 귀신<->사람 번역기

#### 해보고 싶은것
  - 그런거 없음.
  - 그런거 키울생각 전혀 없음.
  - 미친듯이 아무것도 안하고 싶음.
  - 오!나의 귀신님. 에 나오는 박보영이 보고싶음.

#### 생각거리
  - 감정분석에서 기존 회귀분석처럼 감정점수의 수정이 어려운게 아닌, EM알고리즘으로 O(n)복잡도로 학습시키는게 가능??
  - 특정 어휘의 쓰임새가 여럿일때 (예를들면 강아지 : 1. 개과 동물의 새끼, 2. 할머니가 손주를 가리키는 말 ) 2번 의미의 쓰임새가 어떤 어휘들과 연결될 확률이 높은지 계산 하는게 가능할것 같은데 과연 그것의 정확도 및 재현율은?? (생각만함! 논문따위 안찾음)

