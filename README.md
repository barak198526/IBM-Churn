# Telecom Customer Churn Prediction

This portfolio project explores whether a telecom company can identify customers who are likely to cancel their service. When a customer leaves, the company calls it *churn*.

## Management brief

> Our team can call 100 customers each month. Today we choose them at random and offer to review their phone or internet plan. We want to know whether choosing customers differently would help more of them stay. We have the same staff and the same budget.

The call limit, selection method and offer are fictional assumptions for this project.

## Project objectives

The technical goal is to estimate each customer's risk of leaving. The first project decision is how management will judge whether a different call list is worth using.

## Dataset and limitations

The [IBM Telco Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) contains one row per customer. It describes services, contracts, payment methods and charges.

The [IBM dataset description](https://www.ibm.com/docs/en/cognos-analytics/12.1.x?topic=samples-telco-customer-churn) defines `Churn` as whether a customer left within the past month. A future prediction requires information available before the customer leaves. We still need to check what timing the data supports.

## Methodology

The project follows [IBM CRISP-DM](https://www.ibm.com/docs/en/spss-modeler/saas?topic=dm-crisp-help-overview). The [learning log](learning_log.md) tracks individual tasks and decisions.

| Phase | What the project will document |
| --- | --- |
| 1. Business understanding | The decision, business objective, costs and measures of success |
| 2. Data understanding | Data quality, timing, hypotheses and important findings |
| 3. Data preparation | Feature choices, encoding and steps to prevent data leakage |
| 4. Modelling | A simple benchmark, candidate models and reasons for model selection |
| 5. Evaluation | Test metrics, business costs, limitations and recommendations |
| 6. Deployment | A demonstration, instructions for use and priorities for future improvements |

The project is in Phase 1. No model has been trained or evaluated.
