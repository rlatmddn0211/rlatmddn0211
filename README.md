# Seung Woo Kim 김승우

Undergraduate Researcher @ Sogang University  
Human-Centered Artificial Intelligence @ Sangmyung University

**Research Interests**

- Robot Learning
- Reinforcement Learning
- Robotic Manipulation
- Continual Learning
- Computer Vision
- Model Evaluation and Generalization

**[Portfolio](https://universal-citron-8cd.notion.site/Portfolio-57609fa3625183daa0e2015c27a93ac8) · [Blog](https://rlatmddn0211.github.io/) · [Email](mailto:rlatmddn0211@gmail.com)**

<details>
<summary><strong>Publications and Presentations</strong></summary>

**[PhytoAssist: Image-Based Watering Decision Support for Indoor Plants and the Effect of Evaluation Protocol on Irrigation-Treatment Classification](https://github.com/rlatmddn0211/PhytoAssist/blob/main/paper/sensors-26-07975.pdf)**  
Co-first author, *Sensors* (MDPI) 26(24), 7975 (2026)
Special Issue - *Computer Vision and Pattern Recognition for Advanced Smart Agriculture Solutions* — Second Edition (https://www.mdpi.com/journal/sensors/special_issues/57UKF691SS)

[Paper](https://github.com/rlatmddn0211/PhytoAssist/blob/main/paper/sensors-26-07975.pdf) · [Publisher](https://www.mdpi.com/1424-8220/26/24/7975) · [Evaluation code](https://github.com/rlatmddn0211/PhytoAssist/tree/main/reproducibility)

**[RLonaldo: Training a Humanoid to Kick in MuJoCo](https://universal-citron-8cd.notion.site/3b109fa3625180a99bbef263c751e1e0)**  
Final team presentation, Reinforcement Learning course, Sangmyung University (Dec 2025)

</details>

<details>
<summary><strong>Education and Experience</strong></summary>

**Sogang University, MIMIC Lab** · Undergraduate Researcher · Jan 2026 – Present  
For [SABER](https://universal-citron-8cd.notion.site/39a09fa36251805784cdf5135475eee7), I implemented and debugged DrawerOpen and DrawerClose experiments in Meta-World. I used randomized assignments and shuffled pairings to test how sample weighting affects learning.
희소 보상 환경에서의 로봇 조작 정책 학습을 연구하고 있습니다. Meta-World 기반 실험 환경을 구현하고, 학습 샘플의 가중치가 정책 학습에 미치는 영향을 분석하기 위한 대조 실험을 수행했습니다.

**Sangmyung University** · Human-Centered Artificial Intelligence · Mar 2021 – Feb 2027 (expected)  
Bachelor’s degree in progress, GPA 4.17/4.50

- **AI+X Microdegree**, Sangmyung University and KT (Sep 2024 – Dec 2025). KT 연계 인공지능 마이크로디그리 과정 이수
- **Bamboo**, university AI club (Mar 2025 – Jul 2026). 교내 인공지능 동아리 활동 및 딥러닝 논문 리뷰

</details>

<details>
<summary><strong>Selected Projects</strong></summary>

**[Practice Allocation](https://github.com/rlatmddn0211/Robot-Learning-under-Limited-Practice-Budgets)**  (강화학습 정책의 추가 학습에 따른 기존 수행 능력 변화 분석)
I tracked the same evaluation cases before and after 32,000 additional training steps in Meta-World. In one experiment, the success rate stayed at **35.80%**. Of 2,000 paired evaluations, 73 switched from success to failure and 73 went the other way.  
[Training code](https://github.com/rlatmddn0211/Robot-Learning-under-Limited-Practice-Budgets/blob/main/archive/06_retention_interventions/66_retention_intervention_queue_v1/retention_learning.py#L319-L337) · [Results](https://github.com/rlatmddn0211/Robot-Learning-under-Limited-Practice-Budgets/blob/main/archive/06_retention_interventions/68_retention_intervention_result_review_v1/results/20261028T072607Z_review_323af171/report_ko.md) · [Write-up in Korean](https://rlatmddn0211.github.io/posts/robot-policy-retention/)

**[RLonaldo](https://github.com/rlatmddn0211/Reinforcement-Learning-Project)**  (강화학습 기반 휴머노이드 로봇의 축구 킥 동작 학습)
I led a team training a Booster T1 humanoid in MuJoCo. We taught it to stand before training it to kick. The PPO policy kicked the ball forward but lost its balance afterward.  
[Watch the simulated kick](https://universal-citron-8cd.notion.site/3b109fa3625180a99bbef263c751e1e0#3b109fa3625180aba720f7aaa0148150)

**[PhytoAssist](https://github.com/rlatmddn0211/PhytoAssist)**  (컴퓨터 비전 기반 실내 식물 관수 의사결정 지원 시스템)
I annotated about 3,000 images and proposed cropping plants with YOLO before classifying species with MobileNetV2. The [AI+X prototype](https://github.com/rlatmddn0211/KT_AI-X_Project) led to our study of how evaluation splits affect accuracy.

**[SHIFT](https://github.com/rlatmddn0211/SHIFT)**  (법인 차량 공유 환경을 위한 운전자 인수인계 서비스, 현대자동차 차량용 앱 공모전)
I researched how employees share company vehicles and defined what should happen to schedules and notes when drivers switch accounts in a Pleos Connect prototype.

**[Clickbait Detection · 찐인가요?](https://rlatmddn0211.github.io/posts/aix-clickbait/)**  (KoBERT 기반 낚시성 뉴스 기사 탐지)
I led the team, prepared Korean headline–article pairs, and trained a KoBERT classifier to flag misleading headlines.

**[Robot Delivery · 대신가조](https://universal-citron-8cd.notion.site/39a09fa3625180bca152f13ee6f09b36)**  (컴퓨터 비전 기반 배송 물품 검증 서비스)
I tested YOLO on items photographed at SM@COSSTHON and proposed using CLIP to compare each item with its listing before delivery.

</details>

<details>
<summary><strong>Certifications and English Proficiency</strong></summary>

| Credential | Qualification or score |
| --- | --- |
| 정보처리기사 | Engineer Information Processing |
| ADsP | Advanced Data Analytics Semi-Professional (데이터분석 준전문가) |
| OPIc English | Intermediate High (IH) |
| TOEIC | 855 / 990 |

</details>

<details>
<summary><strong>Tools and Study Repositories</strong></summary>

- **Robot learning** — Python, PyTorch, Gymnasium, MuJoCo, Meta-World, Stable-Baselines3
- **Vision and data analysis** — OpenCV, YOLO, MobileNet, NumPy, pandas, scikit-learn
- **Development** — Git, GitHub, Jupyter

**Study repositories**

- [CLIP](https://github.com/rlatmddn0211/CLIP_Implementation) — Zero-shot classification and linear probing on CIFAR-100. [Experiment notes](https://rlatmddn0211.github.io/posts/pr-vlm-code/)
- [LangChain](https://github.com/rlatmddn0211/LangChain_Implementation) — Document retrieval with FAISS and retrieval-augmented generation with LCEL. [Implementation notes](https://rlatmddn0211.github.io/posts/langchain-rag-implementation/)

</details>
