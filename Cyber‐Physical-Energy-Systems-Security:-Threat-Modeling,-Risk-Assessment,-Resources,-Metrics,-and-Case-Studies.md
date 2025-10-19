1. Impact of RPO and RTO Values on DR Solutions
RPO (Recovery Point Objective) refers to the maximum acceptable amount of data loss measured in time.
RTO (Recovery Time Objective) refers to the maximum acceptable delay before systems must be restored after an outage or attack.

In the context of CPES:

Low RPO (e.g., near-zero data loss) is critical for systems like SCADA, PMUs, and real-time control systems, where lost data can lead to incorrect state estimation, control decisions, or cascading failures.

Low RTO (e.g., minutes or seconds) is essential for mission-critical systems such as generation control, load shedding, or frequency regulation, where prolonged downtime can cause blackouts or equipment damage.

Impact on DR Solutions:

High RPO/RTO requirements demand real-time data replication, continuous backup systems, and automated failover mechanisms.

Lower RPO/RTO increases complexity and cost, requiring:

Real-time simulators (e.g., RTDS, Opal-RT)

Hardware-in-the-loop (HIL) setups for validation

Redundant communication paths and control servers

Automated intrusion detection and response systems

 2. Typical System Solutions to Meet Standby Requirements
The paper highlights several testbed and architectural solutions that align with DR and resilience goals:

a. Hardware-in-the-Loop (HIL) Testbeds
Controller HIL (CHIL) and Power HIL (PHIL) allow testing of controllers and physical components in a simulated environment before deployment.

Used to validate recovery strategies and ensure RTO/RPO compliance without risking real systems.

b. Real-Time Simulation (RTS)
Tools like RTDS, Opal-RT, and eMegaSim support real-time modeling of CPES.

Enable digital twin setups for preemptive failure and attack analysis.

c. Hybrid and Co-Simulation Platforms
Combine transmission and distribution (T&D) models with cyber-layer emulation (e.g., EXataCPS, OPNET).

Allow end-to-end impact analysis and recovery strategy validation.

d. Intrusion Detection and Prevention Systems (IDS/IPS)
Deployed at multiple layers (e.g., network, host, process) to detect and mitigate attacks quickly.

Help meet low RTO by enabling rapid response.

e. Battery Energy Storage Systems (BESS)
Used for ride-through support during cyber-attacks (e.g., load-changing attacks).

Provide temporary power to critical loads while systems recover.

f. Defense-in-Depth (DiD) and Redundancy
Multi-layered security (e.g., Purdue Model) with redundant components ensures continued operation even if one layer is compromised.

Supports both low RTO and RPO by preventing single points of failure.

3. Limitations of the Proposed Solutions
a. Cost and Complexity
High-fidelity testbeds (e.g., INL, NREL) are expensive and require specialized expertise.

Real-time simulators and HIL setups are resource-intensive and not easily scalable.

b. Model Accuracy and Fidelity
Software-based testbeds rely on accurate models. Inaccurate models can lead to false confidence in DR capabilities.

EMT and TS simulations have trade-offs between speed and detail.

c. Scalability Issues
Hardware-assisted testbeds are difficult to scale to large, interconnected T&D systems.

Real-time constraints limit the size and complexity of models that can be simulated.

d. Detection and Response Latency
IDS/IPS and anomaly detection systems may introduce delays or false positives, affecting RTO.

Attackers using stealthy techniques (e.g., time-delay attacks) can bypass detection.

e. Interdependency and Propagation Risks
Integrated T&D systems mean failures or attacks can propagate quickly, complicating recovery.

DR plans must account for cyber-physical interdependencies, which are difficult to model fully.

f. Resource and Skill Gaps
Implementing and maintaining advanced DR solutions requires continuous training and updates.

Many solutions assume high adversarial resources (Class II attackers), which may not always be mitigated effectively.

g. Regulatory and Standardization Gaps
Lack of universal standards for CPES recovery can lead to inconsistent RTO/RPO implementations.

Compliance with NERC CIP or similar standards does not guarantee resilience against novel attacks.

for more information about the case study check the link below:
https://ieeexplore.ieee.org/document/9351954