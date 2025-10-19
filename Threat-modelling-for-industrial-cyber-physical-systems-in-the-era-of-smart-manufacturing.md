Threat modelling for industrial cyber physical systems in the era of smart manufacturing

What are the key elements and interdependencies in a cyber-physical system that must be captured in a comprehensive threat model, and why are they critical for accurate risk analysis?

The paper defines a comprehensive threat model through a specific data model. The key elements that must be captured are:

Assets: These are the physical and digital components of the ICPS, like PLCs, HMIs, and servers. They are classified using the Purdue Model to determine their criticality. A Level-1 asset like a PLC has a higher impact than a Level-5 business IT asset.

Threat Actor: The adversary, defined as an Insider or Outsider, along with their specific Skills, Knowledge, and Available Resources.

Vulnerability: A weakness in an asset that can be exploited, such as a known CVE in a firmware.

Threat: The type of harmful action, categorized using the STRIDE model (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege).

Cyber-Attack: The actual malicious event, modeled using adversary Tactics, Techniques, and Procedures (TTPs) from the ICS ATT&CK framework.

Attack Impact: The consequence on the four key areas: Availability, Safety, Integrity, and Confidentiality. The severity is tied to the asset's level.

Attack Detection: How detectable the attack is and what evidence it leaves.

Attack Likelihood: The probability of the attack occurring, based on historical data for that industrial sector.

Risk: The overall potential negative impact, calculated from the Attack Vector and Attack Likelihood.

Mitigation Controls: The proposed countermeasures, which are either technical or management controls.

The interdependencies are critical for accurate risk analysis because they form a chain of causality. A Threat Actor uses their Skills/Resources to perform a Cyber-Attack by exploiting a Vulnerability and a Threat against an Asset. The resulting Attack Impact depends on the Asset's value. The final Risk is a function of the Attack Vector (which itself is a composite of Threat Actor, Vulnerability, Asset, Impact, and Detection) and the Attack Likelihood. Without understanding these relationships, risk analysis is flawed. For instance, knowing a vulnerability exists is useless without understanding the impact and the likelihood of a capable threat actor exploiting it. Failing to classify assets by criticality can lead to protecting less important systems while critical ones remain exposed.

How can threat modelling help identify attack entry points and system vulnerabilities in cyber-physical energy systems, and what are the challenges in doing so effectively?

Threat modelling helps identify attack entry points and vulnerabilities through a structured process:

Asset Scoping: By mapping all assets in the energy system (sensors, controllers, servers) using the Purdue Model, it creates a complete inventory of every potential entry point.

Attack Modelling with ICS ATT&CK: This is the primary method. Analysts build attack trees using the ICS ATT&CK matrix. For example, to attack a control system, an adversary might first perform "Network Connection Enumeration" (an entry point) to find a "Valid Account" (another entry point via compromised credentials) to exploit.

Vulnerability Identification: The process explicitly uses vulnerability scanning and public advisories (e.g., from ICS-CERT) to link known weaknesses to the specific assets identified in the scope.

Data Flow Analysis: Methods like STRIDE applied to Data Flow Diagrams (DFDs) help visualize data movement, highlighting potential entry points for tampering or spoofing.

The challenges in doing this effectively are:

Legacy Systems: Energy systems often have old OT that wasn't designed for connectivity, containing obscure, un-patchable vulnerabilities hard to model.

System Complexity: Accurately modeling all assets, data flows, and their physical interdependencies in a large-scale system like a power grid is extremely difficult.

Evolving Threats: Adversary TTPs change constantly, requiring continuous updates to the threat model based on the latest intelligence from frameworks like ICS ATT&CK.

Data for Likelihood Estimation: Getting good, sector-specific historical data on cyber incidents to calculate Attack Likelihood is hard because organizations are often reluctant to share breach details.

Skill Gap: Effective threat modelling requires a rare combination of IT security, OT engineering, and specific industrial process knowledge.

In the context of CPS threat modelling, how can scenario-specific metrics and risk assessment methodologies be used to prioritise vulnerabilities and guide the development of targeted security countermeasures?

The paper uses a dual-method approach (quantitative and qualitative) based on scenario-specific metrics to prioritize risks and guide countermeasures. A "scenario" is each specific modelled cyber-attack.

First, scenario-specific metrics are gathered for each attack scenario. These metrics include Asset Value, Threat Actor Skills/Resources, Vulnerability Rating, Attack Impact scores (for Confidentiality, Integrity, Availability, Safety), Attack Detection score, and Attack Likelihood.

These metrics are then fed into two risk assessment methodologies for prioritization:

Quantitative Method: This provides a numerical risk score. The formula is Risk = Attack Vector * Attack Likelihood. The Attack Vector is itself a calculated metric based on Threat Actor, Threat Exposure, and Threat Impact. This gives an objective number. An attack with a risk score of 16 is a higher priority than an attack with a score of 4.

Qualitative Method: This uses a Risk Heat Map Matrix. It plots the Attack Vector against the Attack Likelihood to categorize risks as Very High, High, Moderate, Low, or Very Low. All "Very High" risks in the red zone are the top priority.

This prioritized risk list directly guides the development of targeted countermeasures. The Risk Matrix explicitly links each high-priority risk to a specific mitigation control. For example, a "Very High" risk from "PLC Code Changes" is directly linked to the technical control "PLC online code changes monitoring." This ensures resources are focused on implementing specific controls for the most critical risks, rather than applying generic patches everywhere. The paper's ultimate application, the VTM&CG tool, automatically generates and deploys these targeted countermeasures based on the digital twin's metadata, making the mitigation precise and efficient