# Growth Model

A mathematical framework for measuring employee growth through contribution-based performance metrics. You can access the model here: 
[Growth Model](https://mantavyamaan.github.io/Growth_Model/growth-model-console.html)

## Overview

The Growth Model is a role-aware performance evaluation framework designed to measure employee growth using measurable workplace contributions rather than subjective ratings. It quantifies impact across multiple performance pillars while maintaining fairness, transparency, and scalability.

Unlike traditional appraisal systems that rely heavily on manager feedback, this model rewards measurable achievements, meaningful contributions, and business impact through an additive scoring approach.

## Features

- 📈 Contribution-based employee growth evaluation
- 🎯 Role-specific scoring for different job functions
- ⚖️ Transparent and explainable scoring methodology
- 🚀 Rewards measurable business impact and ownership
- 🛡️ Built-in anti-gaming guardrails
- ➕ Bonus framework for exceptional achievements
- 📊 Scalable and customizable scoring system

## Performance Pillars

Five pillars are the same for everyone, and three belong to the role.

| Pillar | Examples of what earns points |
|---|---|
| Delivery & Quality | Tasks finished, big deliverables on time, accepted in the first review |
| Collaboration & Culture | Helping a teammate, sharing knowledge, mentoring |
| Ownership & Impact | Solving a problem alone, improving something, measurable business impact |
| Learning & Growth | Courses, new skills in use, applied feedback |
| Reliability & Work Discipline | Attendance, support in a critical period, healthy working habits |
| Role Output | The core results of the role, such as deals closed or milestones on time |
| Role Process Excellence | Doing the work the right way |
| Role Strategic Impact | What pays off in the long run |

The roles are sales, projects, HR, accounts, team managers and vendor managers.

## How the score works

Every action has a fixed number of points, from 2 for a finished task to 20 for a sales quota milestone. A month's score is the sum of the points, plus recognition, minus points for serious failures. It is added to the lifetime score:

$$EGS_{current}=EGS_{previous}+\sum_{i=1}^{8}P_i+R-D$$

There is no upper limit. The lifetime score grows as people contribute, and only serious failures take points off.

**Guardrails**

- Easy, repeatable actions stop earning points at a limit per month: 20 tasks, 10 times helping a teammate, 8 batches of customer records and 15 follow-ups. The model enforces this itself.
- Every action needs proof, counts in one category only, and small mistakes are not punished. The people who enter the actions look after these three.

**How to read it**

| One month | Meaning | | Three months together | Meaning |
|---|---|---|---|---|
| 0 to 40 | Low contribution | | 0 to 150 | Developing |
| 41 to 70 | Solid | | 151 to 260 | Stable contributor |
| 71 to 100 | Strong | | 261 to 380 | Strong contributor |
| 101 to 140 | Exceptional | | 381 to 500 | High performer |
| 141 and more | Outstanding | | 501 and more | Exceptional performer |

These limits are a starting point. They should be set again with real data after two or three rounds.

## Applications

- Employee performance evaluation
- Growth tracking
- Promotion support
- Performance reviews
- Recognition systems
- HR analytics
- Talent development

## Technologies Used

- Python
- pandas
- JavaScript for the web page

---

*This project demonstrates the application of mathematical modelling to employee growth evaluation through transparent, measurable, and scalable performance analytics.*
