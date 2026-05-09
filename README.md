# RescueGrid Agent — Multi-Agent Disaster Response Planner

RescueGrid Agent is an AI/agent-ready prototype for disaster response coordination. It demonstrates how a multi-agent system can transform messy incident reports into a prioritized rescue plan, resource allocation, risk analysis, and field-team briefing.

## Core problem

During floods, fires, earthquakes, or large public emergencies, response teams often receive scattered information from calls, field notes, social media, sensors, and local reports. The main challenge is not just collecting data, but turning it into a fast, safe, and actionable plan.

RescueGrid Agent helps solve this by simulating an agent workflow that:

- extracts key facts from incident notes
- classifies urgency and affected population
- identifies blocked roads, shelter needs, medical risks, and supply gaps
- assigns limited resources to the highest-impact zones
- generates a clear action plan for field teams
- keeps a reasoning trail for accountability

## Multi-agent logic

The prototype is designed around four cooperating agents:

1. **Signal Intake Agent** — parses raw incident text and extracts locations, hazards, victims, and constraints.
2. **Risk Triage Agent** — scores urgency based on life safety, access difficulty, population vulnerability, and time sensitivity.
3. **Resource Planner Agent** — matches available boats, medics, drones, shelters, food, and transport to affected zones.
4. **Briefing Agent** — turns the plan into a concise operational briefing for responders.

## Long-chain reasoning flow

1. Receive raw incident reports.
2. Normalize the information into structured signals.
3. Detect critical zones and hazards.
4. Estimate urgency score and confidence level.
5. Match needs with available resources.
6. Identify conflicts or resource shortages.
7. Produce a prioritized action plan.
8. Export a field briefing and audit trail.

## What is implemented

This is a static interactive prototype, not a live emergency system. It includes:

- Incident scenario input
- Multi-agent reasoning timeline
- Dynamic urgency score
- Zone priority board
- Resource allocation simulator
- Risk and bottleneck detector
- Field briefing generator
- Audit trail for agent decisions
- Export-ready action plan

## Why it is useful as an AI project

The project clearly demonstrates long-chain reasoning and multi-agent collaboration. It is not just a dashboard; it models how specialized AI agents can work together to make high-stakes operational decisions explainable and actionable.

## Files

```text
index.html   Interactive prototype
README.md    Project explanation
.nojekyll    GitHub Pages compatibility
```

## Future version

A real version could connect to:

- live incident APIs
- GIS maps
- weather/flood sensors
- emergency dispatch systems
- SMS/WhatsApp field reports
- LLM reasoning backend
- human approval workflow

The AI should always assist, not replace, trained emergency response teams.
