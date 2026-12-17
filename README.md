# Seung Woo Kim 김승우

**Robot Learning Engineer**  
[Portfolio](https://universal-citron-8cd.notion.site/Portfolio-57609fa3625183daa0e2015c27a93ac8) · [Technical blog](https://rlatmddn0211.github.io/) · [Email](mailto:rlatmddn0211@gmail.com)

How much of what a robot has learned survives another round of training?

I train and evaluate reinforcement learning policies in simulation. At Sogang University, I work on sparse-reward manipulation as an undergraduate researcher. I study Human-Centered AI at Sangmyung University and expect to graduate in February 2027.

## Robot learning

**[Practice Allocation](https://github.com/rlatmddn0211/practice_allocation)**  
I tracked the same evaluation cases before and after 32,000 additional training steps in Meta-World. In one experiment, the success rate stayed at **35.80%**. Of 2,000 paired evaluations, 73 switched from success to failure and 73 went the other way.  
[Training code](https://github.com/rlatmddn0211/practice_allocation/blob/main/06_retention_interventions/66_retention_intervention_queue_v1/retention_learning.py#L319-L337) · [Results](https://github.com/rlatmddn0211/practice_allocation/blob/main/06_retention_interventions/68_retention_intervention_result_review_v1/results/20261028T072607Z_review_323af171/report_ko.md) · [Write-up in Korean](https://rlatmddn0211.github.io/posts/robot-policy-retention/)

**[RLonaldo](https://github.com/rlatmddn0211/Reinforcement-Learning-Project)**  
I led a team training a Booster T1 humanoid in MuJoCo. We taught it to stand before training it to kick. The PPO policy kicked the ball forward but lost its balance afterward.  
[Watch the simulated kick](https://universal-citron-8cd.notion.site/3b109fa3625180a99bbef263c751e1e0#3b109fa3625180aba720f7aaa0148150)

## Published research

**[PhytoAssist](https://www.mdpi.com/1424-8220/26/24/7975)** · Co-first author, *Sensors* 26(24), 7975 (2026)

I helped design the evaluation and analyze how well image classifiers transferred to new locations. On the same 24,705 plant photos, irrigation-treatment accuracy was 95.63% with random image splits and 40.40% when we held out entire locations.  
[Evaluation code and reproducibility guide](https://github.com/rlatmddn0211/PhytoAssist/tree/main/reproducibility)

**Tools**  Python, PyTorch, Gymnasium, MuJoCo, Meta-World, Stable-Baselines3, OpenCV
