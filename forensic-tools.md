# Forensic Transaction-Graph Tools

## Existing Tools (15+ years in use)

### 1. Circular Transaction Graph Visualization
Force-directed graph layout where accounts are nodes and money flows are edges. Circular topology reveals laundering rings: every node has equal in-degree and out-degree, no source, no sink. Developed for forensic accounting in the late 2000s, now standard in AML compliance suites.

### 2. Cross-Institutional Anti-Money Laundering Autonomous AI Agents (Griffith University + Commonwealth Bank)
Federated LLM framework tracking suspicious transactions across banks without sharing raw data. Privacy-preserving searchable encryption fires alerts when patterns connect across ledgers. Addresses the gap where criminals exploit inter-bank blind spots.

### 3. Neon (UNSW)
Captive LLM reading AUSTRAC suspicious matter reports, producing Sankey diagrams mapping financial flows between government departments, banks, law firms, and politically exposed persons. Built for PNG's FIU, designed to scale.

### 4. BERT Paper-Mill Classifier (QUT, Adrian Barnett)
Trained on 2,200 retracted paper-mill papers, scanned 2.6 million cancer studies. Flagged 261,000 as matching the fingerprint at 91% accuracy. The flagged share rose from 1% in the early 2000s to over 16% by 2022.

## The Gap
None of these tools are pointed at political-class financial flows. They're aimed at criminals, not at the people who write the rules the criminals follow. The circular graph topology is proven; the target selection is the missing piece.

## Design Requirement for IOC Integration
The transaction-graph layer must feed the IOC's activation trigger — a threshold of circular-flow anomalies in public-trust accounts becomes the evidence standard for convening the commission.