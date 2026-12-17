---
layout: post
title: From Sustainability Reporting to Business Value
author: lauripulkkinen
excerpt: A research on how sustainability reporting data can support smarter procurement decisions when material costs and carbon emissions are considered together.
tags:
  - Sustainability
  - Procurement
  - Optimization
  - Supply Chain
  - Carbon Emissions

---

Imagine a company purchasing steel or aluminium for its products. Two suppliers may offer the same material at different prices, but the carbon emissions associated with producing that material can also vary significantly. A lower-emission option might cost more, but how much more? And could changing just a few sourcing choices help the company reduce emissions without significantly increasing costs?

These are the kinds of questions I explored in my master's thesis. The main idea was to investigate whether sustainability data, which companies often collect primarily for reporting purposes, could also be used to support everyday business decisions.

## The challenge: Sustainability data and procurement decisions are disconnected

Companies are increasingly collecting information about the environmental impact of their operations, products and supply chains. European Union regulations, such as the Corporate Sustainability Reporting Directive (CSRD), have contributed to the need for more detailed sustainability information.

An important part of this is understanding emissions that occur outside a company's own operations. These are known as Scope 3 emissions and include, for example, emissions from producing the raw materials and components purchased from suppliers.

At the same time, procurement teams already work with information about suppliers, material prices, quantities and availability. However, sustainability and procurement data often sit in separate systems or spreadsheets and are used for different purposes.

This creates a gap between reporting and decision-making. A company might know its overall emissions and have targets for reducing them, but that information alone does not necessarily show which purchasing decisions would help achieve those targets or what the financial impact would be.

This was the starting point of my research: could we bring these different sources of information together and use them to identify more cost-effective ways to reduce emissions?

## The solution: Bringing cost and carbon data together

To explore this question, I developed an optimization model that combines three types of information: material quantities, procurement costs and carbon emissions.

The starting point is a bill of materials (BOM), which is essentially a list of the materials and components needed to manufacture a product. For each selected material, we can compare different sourcing or production alternatives, each with its own price and carbon footprint.

For example, steel produced using different manufacturing methods can have significantly different emissions. If we know the price and emissions associated with each available option, we can compare how changing the sourcing choices affects the total cost and emissions of the product's materials.

This is where optimization comes in. Rather than comparing each material separately, the model evaluates combinations of alternatives and identifies options that best match the company's objectives.

The tool supports different decision-making scenarios. A company might want to find the least expensive way to achieve a specific emission reduction target. Alternatively, it might have a fixed procurement budget and want to understand how much it could reduce emissions within that limit. The model can also show different trade-offs between cost and emissions when there is no single predefined target.

To demonstrate the concept, I developed a prototype using Microsoft Power Apps and Dataverse, with the optimization calculations implemented in Python. Users can select an optimization scenario, set their targets and review the resulting cost and emission impacts, including which material choices would need to change.

The goal is not to automate procurement decisions entirely, but to give decision-makers a clearer view of their available options.

## What did the experiment show?

<img src="/img/2026-12-from-sustainability-reporting-to-business-value/cost-carbon-pareto-front.png" alt="Cost versus carbon emissions for 1,024 possible sourcing configurations, including the Pareto frontier, the baseline and a solution meeting the 10% emission reduction target" style="width: 90%; height: auto; display: block; margin: 0 auto;" />

To test the approach, I created a small synthetic dataset representing an industrial product with five materials: aluminium, steel, stainless steel, rubber and copper.

Each material had four possible sourcing or production alternatives, resulting in 1,024 possible combinations. The model was used to compare these combinations and identify the trade-offs between total procurement cost and carbon emissions.

One example was a company aiming to reduce material-related emissions by at least 10%. The chart above illustrates the possible material sourcing configurations and their cost–carbon trade-offs, highlighting the solution selected for this target. In the synthetic test case, this solution reduced emissions by 13.67%, while increasing procurement costs by just 0.83% compared to the original configuration.

Another scenario approached the problem from the opposite direction: how much could emissions be reduced if procurement costs were allowed to increase by a maximum of 3%? In this case, the model identified a combination that reduced emissions by 55.16%.

The results also showed that achieving an emission reduction target does not necessarily require changing every material. For example, a 20% reduction target was achieved by changing only two of the five material choices, with a cost increase of 1.30%.

These examples illustrate how optimization can identify combinations of sourcing choices that might not be obvious when materials are evaluated individually.

It is important to note that the dataset was synthetic. The results demonstrate how the model works and what kinds of trade-offs it can identify, rather than representing emission reductions or cost savings achieved by a real company.

## From optimization to business value

The main opportunity is to make better use of information that companies are already collecting or increasingly need to collect.

Consider a manufacturing company that has committed to reducing emissions from purchased materials. Its sustainability team may know the reduction target, while its procurement team manages supplier relationships, prices and purchasing volumes. Bringing this information together would make it easier to evaluate the financial implications of different emission reduction measures before making sourcing decisions.

The same approach could support several practical situations. Procurement teams could compare supplier quotations that differ in both price and carbon footprint, assess the cost of switching to lower-emission production methods, or identify which materials offer the greatest emission reductions for a relatively small additional cost.

This could also improve discussions between sustainability, procurement and production teams. Instead of looking at emissions targets and purchasing costs separately, they could evaluate the same alternatives using a shared set of information.

Of course, real procurement decisions involve more than just cost and emissions. Quality, availability, delivery times, supplier capacity and technical requirements all matter. The optimization model should therefore be seen as a decision-support tool, helping identify promising alternatives rather than making the final sourcing decision.

The broader business opportunity is to turn sustainability information from a reporting requirement into something that can also support operational planning and purchasing decisions.

## What's next?

The prototype demonstrates that cost and carbon data can be combined to explore different procurement scenarios. However, moving from a controlled experiment to a real business environment requires further development.

The most important next step is testing the approach with real procurement and product-level emissions data. This would help determine whether similar cost–carbon trade-offs exist in actual sourcing situations and whether the model provides useful recommendations when practical procurement constraints are included.

Data availability and quality are particularly important. Meaningful comparisons require sufficiently detailed and comparable information about material prices, quantities and emissions. In practice, collecting and connecting this information across suppliers and company systems may be one of the main challenges.

Nevertheless, the concept offers an interesting direction for further development. As companies continue to collect more detailed sustainability information, there may be opportunities to reuse that data in applications that go beyond reporting.

The key takeaway is that sustainability reporting data has the potential to create business value beyond compliance when combined with cost and product data to support procurement decisions.