# AML & Sanctions ML

A curated reference for people building transaction monitoring, sanctions screening and entity matching: peer-reviewed research, patents, datasets, open-source tools and dated industry news. Each entry carries a short note on why it earns its place.

This is a research-and-tools reference, not legal or compliance advice.

## Peer-reviewed research

Venue named per entry. Preprints live in their own subsection below and are not presented as peer reviewed.

- Weber et al., "Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks for Financial Forensics" (KDD 2019 Workshop on Anomaly Detection in Finance - workshop paper) - the paper behind the Elliptic dataset. https://arxiv.org/abs/1908.02591
- Altman et al., a synthetic financial network and agent-based AML benchmark dataset (Scientific Data, Nature portfolio). https://doi.org/10.1038/s41597-023-02569-2
- Zhang et al., "Rule-graph alignment via optimal transport for weakly supervised anomaly detection on transaction graphs" (Journal of King Saud University Computer and Information Sciences, 2026) - weakly supervised transaction-graph anomaly detection that aligns decision-tree rule paths with transaction embeddings via optimal transport, easing the expert-label bottleneck; evaluated on four datasets including Libra Bank. https://doi.org/10.1007/s44443-026-01381-3
- Pavlenko and Hnatushenko, "Semantic Embeddings as a Candidate-Generation Channel for Sanctions Name Screening" (Computer Systems and Information Technologies, 2026) - controlled stress test of commercial embedding models as candidate-generation channels over a fixed OFAC SDN snapshot (7,426 individuals) across four Slavic-name transliteration regimes and hard look-alikes; Gemini embeddings hold Recall@1 under transliteration distance where OpenAI embeddings degrade. https://csitjournal.khmnu.edu.ua/index.php/csit/article/view/660
- Oni, "When the label arrives late: label latency and alert budgets in anti-money laundering machine learning" (FUDMA Journal of Accounting and Finance Research, 2026) - measures how AML model performance holds up when investigation outcomes arrive 0 to 90 days late, on the synthetic SAML-D benchmark and the real Elliptic Bitcoin dataset; treating unresolved cases as legitimate cuts average precision by 31 to 44 per cent on Elliptic. Delays are simulated and SAML-D is synthetic, as the abstract notes. https://fujafr.fudutsinma.edu.ng/index.php/fujafr/article/view/457
- Akter et al., "Temporal-Structural Stress Testing and Cross-Granularity Robustness Evaluation of Graph AI for Cryptocurrency AML Detection" (EAI Endorsed Transactions on AI and Robotics, Sep 2026) - compares tree ensembles and graph models on Elliptic transactions and Elliptic2 subgraphs. On the chronological Elliptic test split, the authors report 0.570 AUPRC for Extra Trees versus 0.381 for strict-temporal GraphSAGE, a reason to include strong tabular baselines before claiming graph-model gains. https://publications.eai.eu/index.php/airo/article/view/13658

### Preprints

Clearly marked; promoted to the peer-reviewed section only when a venue is confirmed.

- Dang, "Temporal Motif Features for Anti-Money Laundering on Transaction Graphs" (Zenodo preprint, Dec 2026) - benchmarks time-cutoff graph features on Elliptic and PaySim, with checks for split overlap and scaling fitted only on training rows. The report cautions that near-perfect scores on its synthetic banking set are a pipeline check, not evidence of real-world performance. https://zenodo.org/records/24845892/files/technical_report.pdf
- "Can Open LLMs Clear Sanctions-Screening Alerts? A Pre-registered Test on Public Sanctions Lists with Turkish Name Variants" (arXiv preprint, Nov 2026) - tests open-weight LLMs on level-1 alert disposition using 12,200 synthetic customers built from the UK and EU lists. The models cut level-2 referrals against a date-clause rule but failed to escalate 1.5% to 2.2% of listed persons, and the registered non-inferiority result held only because of a construction error the authors report. Their conclusion: use such models only behind a deterministic date check, with every name doubt escalated. https://arxiv.org/abs/2611.28914
- "Pricing Cross-Bank Context in Federated Anti-Money Laundering" (arXiv preprint, Oct 2026) - pricing shared cross-bank context in federated AML; pairs with the federated-AML patents below. https://arxiv.org/abs/2610.35996
- "AMLBench: A Real-Incident Benchmark for Agentic Blockchain Anti-Money Laundering" (arXiv preprint, Nov 2026) - 24 real-world cases and 5.05M Ethereum transfer records for testing whether LLM agents can trace illicit funds from limited clues. https://arxiv.org/abs/2611.02530
- "TRACK: Multiple Instance Learning for Anti-Money Laundering in Transaction Networks" (arXiv preprint, Nov 2026; per the preprint, accepted at WSDM 2027) - recasts account-level AML detection as multiple instance learning over an account's transactions instead of aggregating first; outperforms tabular and graph baselines on five AML datasets under account-window supervision alone. https://arxiv.org/abs/2611.06035
- "Leveraging Time-Series Foundation Models for Financial Crime Detection" (arXiv preprint, Oct 2026) - summarizes each account's transaction history with a frozen time-series foundation model and enriches each transaction's representation with that temporal context; improves PR-AUC over the strongest evaluated baseline on five of six AMLWorld datasets, with further gains feeding the representations into a GNN. https://arxiv.org/abs/2610.29667
- "Tracing Money Laundering Across DeFi, Bridges, and Mixers on Ethereum" (arXiv preprint, Oct 2026) - FPTracer recovers intra-transaction asset-flow paths, classifies cross-chain intent without pre-collected bridge information, and analyzes post-mixer laundering flows; evaluated on 20 real laundering cases, surfacing 30 previously unreported bridge uses. https://arxiv.org/abs/2610.32210
- "PersonaAgent: Retrieval-Augmented Transaction Anomaly Scoring with Refreshable Multi-Entity Persona Memory" (arXiv preprint, Nov 2026) - keeps refreshable persona memory of entity behavior signals and retrieves them at inference to augment a base anomaly classifier, addressing behavior drift between production model refreshes; benchmarked with anomaly detection models at Visa. https://arxiv.org/abs/2611.08094
- "SALT-GNN: Handling Dense Neighborhoods in Anti-Money Laundering Graphs via Statistics-Aware Attention" (arXiv preprint, Jul 2026) - recipient-degree stratified evaluation shows AML GNN performance degrades in dense recipient contexts on HI-Small, HI-Medium and AMLSim, tracing the gap to multiset non-discriminability and cardinality blindness; a useful check before trusting aggregate F1 on transaction graphs. https://arxiv.org/abs/2607.10131

- "MINT: Mitigating Structural Inconsistency via Attentive Message Passing for Financial Anomaly Detection" (arXiv preprint, Oct 2026) - combines discrepancy-aware directed message passing, transaction-salience edge weighting and positive-unlabeled learning for scarce illicit-account labels; evaluated on two public transaction benchmarks and one proprietary dataset. https://arxiv.org/abs/2610.34950
- "Directed-Hypergraph Analytics and Fragility Testing for Anti-Money Laundering" (arXiv preprint, Oct 2026) - adds graph and directed-hypergraph features to Elliptic++ illicit-address classification and tests suspicious-flow motifs by removing high-risk intermediaries; a study of higher-order structure, not proof of real-world disruption. https://arxiv.org/abs/2610.24274
- "DOiT: Better Money-Flow Ranking Can Coexist with Worse Account Selection in Anti-Money Laundering Review" (arXiv author version, Nov 2026; the authors state it is the ICAIF '26 paper, ACM DOI 10.1145/3858063.3858842, not confirmed against the ACM page) - at equal review capacity, tests whether a GNN that ranks money-flow evidence should also reorder the account queue; reports on AMLWorld and AMLNet that reordering hurts higher-yield upstream orders and helps lower-yield ones. Code: https://github.com/recordame/DOIT. https://arxiv.org/abs/2611.27809
- "Detecting Illicit Bitcoin Transactions for Anti-Money-Laundering Monitoring: A Temporal and Interpretable Machine Learning Benchmark on the Elliptic Dataset" (preprint on Europe PMC, Nov 2026) - trains logistic regression, random forest and XGBoost on earlier time steps and tests on later ones, with concept-drift and SHAP analysis; the authors say it proposes no new algorithm and report performance dropping as the test window moves away from the training window. https://europepmc.org/article/PPR/PPR1376095

## Patents

Publication type is stated per entry: a B-number publication is a granted patent, an A-number publication is an application. Publication type says nothing about current legal status or enforceability, which we do not assess.

- US12045716B2 (granted) - Federated learning system and method for detecting financial crime behavior across participating entities. https://patents.google.com/patent/US12045716B2/en
- US10607227B2 (granted) - System, method, and computer program product for detecting potential money laundering activities. https://patents.google.com/patent/US10607227B2/en
- US10438297B2 (granted) - Anti-money laundering platform for mining and analyzing data to identify money launderers. https://patents.google.com/patent/US10438297B2/en
- US20250103810A1 (application, not granted) - Large language model for sanctions AI-assisted automation. https://patents.google.com/patent/US20250103810A1/en
- EP4632653A1 (application, not granted) - "Machine learning system and method for watchlist identity resolution and monitoring"; combines contextual identity data, semantic identity modeling and graph-based clustering for watchlist matching. An architectural reference, not evidence of matching accuracy or current legal status. https://patents.google.com/patent/EP4632653A1/en

## Datasets

- OpenSanctions Pairs - sanctions/OSINT entity-matching judgments. The current grouped release includes replay-time entity evidence and cluster labels for leakage-safe evaluation: split by cluster partition, not by row. Its download requires a delivery token; the older public snapshot is CC-BY-NC 4.0 for non-commercial research, not an unrestricted commercial dataset. [Current release docs](https://www.opensanctions.org/docs/opensource/pairs/) · [Older public snapshot](https://huggingface.co/datasets/sanctions-er-anon/opensanctions_pairs)
- IBM AMLSim - synthetic AML transaction generator and benchmark; the standard sandbox when real laundering labels are unobtainable. https://github.com/IBM/AMLSim
- Elliptic Data Set - 200k Bitcoin transactions with licit/illicit labels; the benchmark most graph-AML papers report on. https://www.kaggle.com/datasets/ellipticco/elliptic-data-set
- IEEE-CIS Fraud Detection - real e-commerce transactions from Vesta; the reference tabular fraud benchmark. https://ieee-dataport.org/documents/ieee-cis-fraud-detection
- PaySim - synthetic mobile-money simulation for testing detection logic at scale. https://github.com/EdgarLopezPhD/PaySim
- CHASE-AML - lifecycle-aware synthetic banking benchmark (33M settled transactions, 500k accounts) with 26 suspicious typologies and annotated single-path and branching laundering cases; case, path and stage metadata lets alert reach across cases be evaluated separately from plain transaction ranking. CC-BY 4.0, first public release November 2026; ships data and dictionary only, no generator or evaluation code. https://doi.org/10.5281/zenodo.24242391

## Open-source tools

- OpenSanctions - consolidated sanctions/PEP/crime data as an open dataset and API. https://github.com/opensanctions/opensanctions
- Moov Watchman - sanctions list search and screening API; production-grade screening code you can read and run. https://github.com/moov-io/watchman
- yente - self-hostable search, retrieval and matching API for FollowTheMoney entities, including custom watchlists; the open-source core of the hosted OpenSanctions API. MIT-licensed code does not remove separate OpenSanctions data-license requirements for commercial use. https://github.com/opensanctions/yente

## Regulator list sources

Primary sources for sanctions list data.

- OFAC Sanctions List Search (US). https://sanctionssearch.ofac.treas.gov/
- UN Security Council Consolidated List. https://main.un.org/securitycouncil/en/content/un-sc-consolidated-list
- EU Consolidated Financial Sanctions List. https://data.europa.eu/data/datasets/consolidated-list-of-persons-groups-and-entities-subject-to-eu-financial-sanctions?locale=en
- UK OFSI Consolidated List. https://www.gov.uk/government/publications/the-uk-sanctions-list

## Industry news

Dated entries only: advisories, guidance and enforcement actions with a lesson for builders. News is never cited as research; marketing noise stays out.

Sources watched:

- FinCEN advisories. https://www.fincen.gov/resources/advisoriesbulletinsfact-sheets/advisories
- FATF publications. https://www.fatf-gafi.org/en/publications.html

Entries:

- 2026-12-23: Moov Watchman v1.7.0 matches the same EVM wallet address across EVM currency tickers, so a list entry recorded as ETH can match a query sent as USDC or ARB. Both sides need a valid `0x` address and an EVM ticker; other formats, such as USDT on TRON, are not cross-matched. Record the Watchman version when comparing screening results. https://github.com/moov-io/watchman/releases/tag/v1.7.0
- 2026-12-22: U.S. Treasury proposes adding a subset of Sayari's corporate data to Do Not Pay for business-entity screening. Agencies would receive high-level risk matches, not the underlying records. A match would not be the sole basis for adverse action without further verification. This is a proposed designation, not an adopted change or an open dataset. https://www.federalregister.gov/documents/2026/12/22/2026-26033/designation-of-sayari-dataset-into-do-not-pay-working-system
- 2026-12-18: FinCEN publishes a Financial Trend Analysis of identity-related suspicious activity in Bank Secrecy Act filings from 2019 to 2025. About 2.28 million reports filed in 2025 identified about $319 billion in suspicious activity. The amount can include attempted or unpaid transactions and is not a measure of confirmed losses. https://www.fincen.gov/sites/default/files/100/FTA-Fraud-Dominates-Threat-Landscape.pdf
- 2026-12-18: AMLA opens a consultation on draft Guidelines on risk factors and suspicious indicators. The draft brings seven mandates into one set of guidelines and covers politically exposed persons, geographic risk and sector-specific indicators. This is a consultation, not final guidance. https://www.amla.europa.eu/press-release-amla-consults-new-eu-wide-risk-factor-guidelines_en
- 2026-12-17: FATF and GAFILAT publish their mutual evaluation of Mexico and place the country in enhanced follow-up. The report identifies gaps in access to accurate, up-to-date beneficial ownership information and in the quality of suspicious transaction reporting. This is an evaluation, not a rule change. https://www.fatf-gafi.org/en/publications/Mutualevaluations/mexico-mer-2026.html
- 2026-12-15: AUSTRAC describes its updated targeted financial sanctions guidance. It distinguishes Australia's DFAT Consolidated List from foreign watchlists, which may inform risk assessment but do not by themselves create Australian sanctions obligations. For screening systems, keep the source list attached to each match so reviewers can tell which framework it belongs to. https://www.austrac.gov.au/news-and-media/article/whats-new-our-guidance
- 2026-12-11: yente 5.6 changes fuzzy candidate retrieval for names and addresses without changing the scoring step. The release ignores the retired `YENTE_MATCH_FUZZY` setting. Record the yente version when comparing screening results across releases, since scoring can see a different set of candidates. https://github.com/opensanctions/yente/releases/tag/v5.6.0
- 2026-12-07: FATF publishes a policy statement on the effective risk-based approach. It calls for dynamic sector risk assessments and asks firms and supervisors to judge measures by how well they reduce risk, rather than by whether processes were completed. This is a policy statement, not a new rule. https://www.fatf-gafi.org/en/news/strategic-dialogue-2026.html
- 2026-12-02: AMLA publishes two sets of guidelines, one on business-wide money laundering and terrorist financing risk assessment and one on ongoing monitoring of business relationships - the monitoring guidelines are the reference text for transaction-monitoring design in the EU; both apply from 1 January 2028 and will replace the matching EBA guidelines, and this is a regulator publication, not compliance advice. https://www.amla.europa.eu/press-release-amla-publishes-guidelines-assessing-and-monitoring-money-laundering-risks_en
- 2026-12-01: FATF, APG and CFATF publish their mutual evaluation of the United States. They identify gaps in timely access to beneficial ownership information and in suspicious activity reporting coverage, and place the U.S. in enhanced follow-up. This is an evaluation, not a rule change. https://www.fatf-gafi.org/en/publications/Mutualevaluations/united-states-mer-2026.html
- 2026-11-30: AMLA submits final draft implementing technical standards for a common EU format for suspicion reports and transaction records to the European Commission - a data-schema reference for suspicious-activity reporting pipelines; the Commission has yet to adopt it, and the stated application dates are 10 July 2031 for transaction records and 10 July 2032 for suspicion reports. https://www.amla.europa.eu/press-release-amla-finalises-standards-common-eu-format-reporting-suspicions_en
- 2026-11-23: OFAC sanctions over two dozen Iranian exchange houses, front companies and key personnel under Operation Economic Outcast - the release maps the rahbar-company structure and Dubai/Hong Kong front-company layering behind Iran's shadow banking, a concrete network typology to pair with the Oct 1 FinCEN A7 alert. https://home.treasury.gov/news/press-releases/sb0699/

- 2026-11-23: FinCEN Financial Trend Analysis identifies approximately $14.7 billion in U.S. financial activity (January 2025 - August 2026) potentially linked to Iranian shadow banking, derived from SAR filings - SAR-derived scale and typology data to pair with the same day's OFAC designations and the Oct 1 A7 alert. https://www.fincen.gov/news/news-releases/treasury-identifies-nearly-15-billion-potential-iranian-shadow-banking

- 2026-11-19: Treasury/OFAC designates three individuals and two companies linked to Southeast Asian cyber scam centers - a concrete operator, corporate-affiliation and armed-group protection network for entity-linking and scam-flow monitoring research; the release and SDN update provide complementary narrative and structured identifiers. [Treasury release](https://home.treasury.gov/news/press-releases/sb0695) · [OFAC list update](https://ofac.treasury.gov/recent-actions/20261119)

- 2026-11-17: FinCEN proposes changes to customer due diligence requirements, including beneficial-owner information and repeat account-opening checks - a proposal to track for onboarding schemas and entity-resolution workflows, not a final rule or a new effective requirement. [Treasury announcement](https://home.treasury.gov/news/press-releases/sb0691/) · [Federal Register proposal, published November 19](https://www.federalregister.gov/documents/2026/11/19/2026-23614/customer-due-diligence-requirements-for-covered-financial-institutions)

- 2026-09-03: FinCEN Alert FIN-2026-Alert005 on scam centers - typologies worth encoding in monitoring rules. https://www.fincen.gov/system/files/2026-08/FinCEN-Alert-Scam-Centers.pdf
- 2026-10-01: FinCEN Alert FIN-2026-Alert007 on the A7 shadow banking network - typologies and SAR filing terms for sanctions-evasion monitoring, including digital asset channels. https://www.fincen.gov/system/files/2026-10/FinCEN-Alert-A7-Network.pdf
- 2026-10-09: OFAC settles with Pegasus Worldwide Logistics for $175,015 over apparent sanctions and reporting violations. A designated China-based supplier changed its name but kept the phone number and email address shown on the SDN List; the firm checked only the new name, although its own policy covered those other fields. A concrete test case for screening pipelines: match phone and email identifiers as well as names, before the transaction starts. https://ofac.treasury.gov/media/937206/download
- 2026-10-15: FinCEN Alert FIN-2026-Alert008 on abuse of religious charity networks - typologies and SAR filing request relevant to NGO/correspondent-bank monitoring rules. https://www.fincen.gov/system/files/2026-10/FinCEN-Alert-Iranian-Charity-Network-Abuse.pdf
- 2026-10-30: FinCEN Alert FIN-2026-Alert009 on risks associated with foreign-agent-directed transactions through U.S. money services businesses - SAR key term FIN2026FOREIGNAGENT for cross-border MSB monitoring rules. https://www.fincen.gov/system/files/2026-10/FinCEN-Alert-Foreign-Agent-Directed-Transactions.pdf
- 2026-10-30: FinCEN Notice FIN-2026-NTC2 on the use of charities and non-profit organizations for illicit activity - NGO-abuse typologies paired with the Minnesota fraud-prevention measures. https://www.fincen.gov/system/files/2026-10/FinCEN-Notice-Illicit-Activity-Charities-Non-Profit-Org.pdf
- 2026-10-30: FATF October 2026 Plenary outcomes - Bulgaria, Cote d'Ivoire, Democratic Republic of the Congo and Monaco removed from increased monitoring (grey-list effective dates for screening); Mexico and U.S. mutual evaluation reports adopted; first report under the FATF fraud roadmap on scam compounds. https://www.fatf-gafi.org/en/publications/Fatfgeneral/outcomes-fatf-plenary-october-2026.html
- 2026-10-30: FATF launches a targeted review of virtual-asset Standards implementation - country-by-country review focused on jurisdictions with materially important VASP activity (MIVA), pushing R.15 implementation; expect tighter expectations for VASP compliance and wallet/VA screening tooling. https://www.fatf-gafi.org/en/publications/Fatfrecommendations/launch-targeted-review-strengthen-standards-virtual-assets.html
- 2026-11-05: FATF publishes "Combating End-to-End Illicit Financial Flows linked to Scam Compounds" (the fraud-roadmap report adopted at the October plenary) - maps the payment, virtual-asset, technology and telecom infrastructure scam networks depend on, with disruption approaches before and after victim payments; typology source for scam-flow monitoring rules. https://www.fatf-gafi.org/en/news/combating-illicit-financial-flows-linked-to-scam-compounds.html
- 2026-11-06: FinCEN order under Operation Economic Outcast severs MEXC Global from the U.S. financial system - the CVC exchanger facilitated at least $16 billion in illicit finance including IRGC-Qods Force flows; counterparty-risk signal for crypto on/off-ramp screening rules. https://home.treasury.gov/news/press-releases/sb0685
- 2026-11-06: OFAC sanctions eight Canadian money services businesses enabling the Iranian regime (Operation Economic Outcast) - MSB-based sanctions-evasion typology to pair with the Oct 1 FinCEN A7 shadow-banking alert. https://home.treasury.gov/news/press-releases/sb0686

- 2026-11-02: OpenSanctions technical update announces UK birthplace/passport parsing changes and Swiss designation-metadata/nationality changes effective November 16 - useful regression-fixture and match-score-drift checks for screening-data pipelines; provider-announced data changes, not new sanctions designations. https://discuss.opensanctions.org/t/technical-updates-for-november-2026/389/1

## Reproducible evaluations

- stream-fraud - reproducible streaming fraud-detection evaluation (maintainer's own project). https://github.com/RishabhPande/stream-fraud

## Neighbor lists

- AI4Risk awesome-fraud-detection. https://github.com/AI4Risk/awesome-fraud-detection
- benedekrozemberczki awesome-fraud-detection-papers. https://github.com/benedekrozemberczki/awesome-fraud-detection-papers
- safe-graph graph-fraud-detection-papers. https://github.com/safe-graph/graph-fraud-detection-papers
