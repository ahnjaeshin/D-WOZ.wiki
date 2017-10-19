Welcome to the D-WOZ wiki!


TODO: 

speech -> front -> text -> back -> matching -> text -> front -> speech

speech 처리는 주요 요구사항이 아님!!!!!!!!
text algorithm ml 보통은 하나의 타겟 function

-> 오류가 나면 어떻게 ? 저번에 이야기한 brain signal 갑자기 튀는거, outlier, anormal analysis in dl

어떻게 ml알고리즘이 exception을 내고, 사람 인풋을 학습에 고려?
interruption에 어떻게 대응?

i-don't-know network
Gan 공부하기
QA system을 위한 seq2seq?
meta-network -> 메타 인지에 대한 공부 필요

AlphaGo-Zero

```
지금 해석성(AI가 무얼 어떻게 판정하고 있는지 알 수 있는가?) 이슈에 의해 개발이 두 방향으로 갈라지고 있습니다. 하나는 성능을 우선하고 해석성을 밀어두는 방향이고 다른 쪽은 해석성을 얻고 성능을 밀어두는 방향입니다. 이 논문은 그 대비를 확실히 한 의미가 있습니다. 저희도 일부 파트는 해석성을 무시하고 성능을 추구하는 방향을 준비하는게 합리적이긴 합니다. 그럴 경우 이 논문처럼 RL을 사용하는게 대세입니다. 저희같은 이미지 분석에 있어서는 아직 RL이 쓸모를 보이는 how-to가 아직 명확하지 않기는 하지만 연구들이 활발히 이뤄지고는 있을거라 봅니다.



neuralix [9:53 AM] 
우리의 경우에 이번 알파고 제로 같은 AI가 나온다면, (바둑 룰을 알려주듯이) 아주 소수의 이미지만 주고, 내부 에이전트끼리 영상을 생성하고 또 분류하면서 스마트해져가는거지 싶습니다. 중간중간에 (Old 알파고와의 대국처럼) 좀 더 큰 데이터셋에 대해 성능을 보이면서요.
```