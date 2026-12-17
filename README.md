# Seung Woo Kim 김승우

**Robot Learning Engineer**  
[Portfolio](https://universal-citron-8cd.notion.site/Portfolio-57609fa3625183daa0e2015c27a93ac8) · [Technical blog](https://rlatmddn0211.github.io/) · [PhytoAssist paper (PDF)](https://github.com/rlatmddn0211/PhytoAssist/blob/main/paper/sensors-26-07975.pdf) · [Email](mailto:rlatmddn0211@gmail.com)

I train robot policies in simulation and test which skills survive further training. At Sogang University’s MIMIC Lab, I study how robots learn manipulation tasks from sparse rewards.

<details>
<summary><strong>Publications and Presentations</strong></summary>

**[PhytoAssist: Image-Based Watering Decision Support for Indoor Plants and the Effect of Evaluation Protocol on Irrigation-Treatment Classification](https://github.com/rlatmddn0211/PhytoAssist/blob/main/paper/sensors-26-07975.pdf)**  
Co-first author, *Sensors* 26(24), 7975 (2026)

I helped design the evaluation and analyzed how well image classifiers transferred to new locations. On the same 24,705 plant photos, irrigation-treatment accuracy was 95.63% with random image splits and 40.40% when we held out entire locations.

[Paper](https://github.com/rlatmddn0211/PhytoAssist/blob/main/paper/sensors-26-07975.pdf) · [Publisher](https://www.mdpi.com/1424-8220/26/24/7975) · [Evaluation code](https://github.com/rlatmddn0211/PhytoAssist/tree/main/reproducibility)

**[RLonaldo: Training a Humanoid to Kick in MuJoCo](https://universal-citron-8cd.notion.site/3b109fa3625180a99bbef263c751e1e0)**  
Final team presentation, Reinforcement Learning course, Sangmyung University (Dec 2025)

</details>

<details>
<summary><strong>Education and Experience</strong></summary>

**Sogang University, MIMIC Lab** · Undergraduate Researcher · Jan 2026 – Present  
For [SABER](https://universal-citron-8cd.notion.site/39a09fa36251805784cdf5135475eee7), I implemented and debugged DrawerOpen and DrawerClose experiments in Meta-World. I used randomized assignments and shuffled pairings to test how sample weighting affects learning.

**Sangmyung University** · Human-Centered Artificial Intelligence · Mar 2021 – Feb 2027 (expected)  
Bachelor’s degree in progress, GPA 4.17/4.50

- **AI+X Microdegree**, Sangmyung University and KT (Sep 2024 – Dec 2025). Projects in computer vision, text classification, and sensor data analysis.
- **Bamboo**, university AI club (Mar 2025 – Jul 2026). Deep learning study sessions and paper reviews.

</details>

<details>
<summary><strong>Selected Projects</strong></summary>

**[Practice Allocation](https://github.com/rlatmddn0211/practice_allocation)**  
I tracked the same evaluation cases before and after 32,000 additional training steps in Meta-World. In one experiment, the success rate stayed at **35.80%**. Of 2,000 paired evaluations, 73 switched from success to failure and 73 went the other way.  
[Training code](https://github.com/rlatmddn0211/practice_allocation/blob/main/06_retention_interventions/66_retention_intervention_queue_v1/retention_learning.py#L319-L337) · [Results](https://github.com/rlatmddn0211/practice_allocation/blob/main/06_retention_interventions/68_retention_intervention_result_review_v1/results/20261028T072607Z_review_323af171/report_ko.md) · [Write-up in Korean](https://rlatmddn0211.github.io/posts/robot-policy-retention/)

**[RLonaldo](https://github.com/rlatmddn0211/Reinforcement-Learning-Project)**  
I led a team training a Booster T1 humanoid in MuJoCo. We taught it to stand before training it to kick. The PPO policy kicked the ball forward but lost its balance afterward.  
[Watch the simulated kick](https://universal-citron-8cd.notion.site/3b109fa3625180a99bbef263c751e1e0#3b109fa3625180aba720f7aaa0148150)

**[PhytoAssist](https://github.com/rlatmddn0211/PhytoAssist)**  
I annotated about 3,000 images and proposed cropping plants with YOLO before classifying species with MobileNetV2. The [AI+X prototype](https://github.com/rlatmddn0211/KT_AI-X_Project) led to our study of how evaluation splits affect accuracy.

**[SHIFT](https://github.com/rlatmddn0211/SHIFT)**  
I researched how employees share company vehicles and defined what should happen to schedules and notes when drivers switch accounts in a Pleos Connect prototype.

**[Clickbait Detection · 찐인가요?](https://rlatmddn0211.github.io/posts/aix-clickbait/)**  
I led the team, prepared Korean headline–article pairs, and trained a KoBERT classifier to flag misleading headlines.

**[Robot Delivery · 대신가조](https://universal-citron-8cd.notion.site/39a09fa3625180bca152f13ee6f09b36)**  
I tested YOLO on items photographed at SM@COSSTHON and proposed using CLIP to compare each item with its listing before delivery.

</details>

<details>
<summary><strong>Honors and Awards</strong></summary>

**3rd place, Product Price Prediction Competition** · Bamboo AI Club, Sangmyung University · Dec 2025  
I used product names and images to predict prices in the club’s internal competition hosted on Kaggle.

</details>

<details>
<summary><strong>Certifications and English Proficiency</strong></summary>

| Credential | Qualification or score | Date |
| --- | --- | --- |
| ADsP | Advanced Data Analytics Semi-Professional (데이터분석 준전문가) | Sep 2025 |
| OPIc English | Intermediate High (IH) | Oct 2025 |
| TOEIC | 855 / 990 | Mar 2026 |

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
