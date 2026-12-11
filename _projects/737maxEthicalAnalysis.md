# MAE4300 Boeing 737 MAX: An Ethical Analysis Using the Luegenbiehl Framework

## Background

The 737 MAX crashes were a failure of the whole sociotechnical system, not of one component, and regulatory compliance did not make the system safe. Lion Air Flight 610 (October 29, 2018) and Ethiopian Airlines Flight 302 (March 10, 2019) killed all 346 people aboard when MCAS, a flight-control function, repeatedly pushed the nose down (NTSB, ASR-19-01, Sept. 19, 2019). Boeing added MCAS to counter a nose-up tendency from the MAX's larger engines, and a single angle-of-attack (AOA) sensor could trigger it. The aircraft was certified as a derivative of the 737-800, relying heavily on Boeing's own safety assessments (U.S. DOT OIG, Feb. 23, 2021).

The case is a wicked* problem* (Madhavan, 2024): hard problems (sensor design, software logic), soft problems (pilot behavior, oversight roles) and messy problems (competing views of what counts as "safe") interact, so fixing the defect alone could not resolve it. Core stakeholders were Boeing's engineers and executives and the pilots; direct stakeholders were the FAA, airlines, passengers and families; indirect stakeholders were foreign regulators, shareholders, Congress and the public (Bourne, 2006). I apply the ten-step Luegenbiehl (2017) framework to three issues and argue what individuals, Boeing and the regulatory system should have done differently.

## Ethical Issues, Scope, and Evidence

From the ten ethical issues I identified in Week 7, I focus on three that sit upstream of the rest, because each shaped design, testing, certification, training and communication. The others, such as simulator training or manual contents, mostly follow from them:

1. **Management and safety warnings.** When concerns about MCAS repeated activation were raised internally, what should the executives and managers who approved the rollout have required before certification and delivery?
2. **Regulatory independence.** When the FAA delegated and expedited certification of the MAX as a derivative aircraft, what independent verification should it have kept for itself?
3. **Commercial pressure and disclosure.** When commercial commitments narrowed which safety features could be considered, what were Boeing's decision-makers' obligations to resist that pressure and to tell pilots and airlines about MCAS?

### Relevant facts

**Material.** MCAS activated if either AOA sensor passed a threshold, and it re-activated about five seconds after a pilot countered it with trim; the Lion Air crew faced more than 20 such inputs in about six minutes. Boeing classified uncommanded MCAS as "major," not "hazardous" or "catastrophic," assuming prompt pilot response. Simulator tests never combined the erroneous-AOA failure with the resulting alerts, so pilot workload went unvalidated (NTSB, ASR-19-01, Sept. 19, 2019). The AOA DISAGREE alert worked only with an optional indicator (U.S. DOT OIG, Feb. 23, 2021, p. 24).

**Individual.** In 2016 Boeing engineers discussed whether repeated MCAS activation could leave pilots fighting a large mistrim, but treated it as no "real requirement violation" and never tested it (U.S. House Committee on Transportation and Infrastructure, Sept. 2020, pp. 109-111). The preceding Lion Air flight survived because its captain used the trim cutout switches and reported the alerts, while the next crew lacked that knowledge (NTSB, ASR-19-01, Sept. 19, 2019).

**Organizational.** Boeing applied generic pilot-response assumptions, and FAA guidance permitted them; the FAA's key human-error guidance dated to 1988 (NTSB, ASR-19-01, Sept. 19, 2019). The MAX was certified as a derivative of the 737-800, focusing review on changed areas rather than aircraft-level interactions (U.S. DOT OIG, Feb. 23, 2021, pp. 5-7, 10-14).

## Assumptions and Definitional Clarification

### Reasonable assumptions

Some key facts are not public, so I assume the following:

| Missing fact | Reasonable assumption |
| --- | --- |
| Who kept MCAS at "major" after its 2016 expansion | Boeing safety analysts decided, and senior management accepted it (NTSB, ASR-19-01, Sept. 19, 2019). |
| Why Boeing reused generic pilot-response assumptions | Reuse saved time, and no one challenged them (NTSB, ASR-19-01, Sept. 19, 2019). |
| How deeply the FAA verified the classification | The FAA reviewed Boeing's analysis rather than testing it (NTSB, ASR-19-01, Sept. 19, 2019). |

In each case, an early decision went unchallenged.

### Defining value-laden terms

| Term | Boeing | Families | FAA | Effect on judgment |
| --- | --- | --- | --- | --- |
| Safety | Meeting every certification requirement | No foreseeable preventable harm | Verifying compliance before operation | Under compliance, Boeing looks defensible; under foreseeable harm, certifying an untested single-sensor system is a failure. |
| Transparency | Technically accurate information to regulators | Clear disclosure of safety-critical details to everyone affected | Timely, complete data for oversight | Under compliance, engineers defer to hierarchy; under public transparency, they must make risks visible. |
| Impartiality | Predictable rule application | No stake in the manufacturer's success | Delegation so limited staff can oversee | Delegation is fine under consistency but compromised under independence. |

Accountability and responsibility split the same way, between procedure and ownership of outcomes. I use the broader meanings, because engineering codes rest on public welfare, not minimum compliance.

## Ethical Analysis

I use the ASME canons as numbered in the course: Canon 1 (public safety, health and welfare), Canon 2 (competence), Canon 4 (faithful agent for employers), Canon 5 (reputation on merit) and Canon 7 (objective, truthful public statements).

**Issue 1: Management and safety warnings.** Pilots, passengers and families were most affected, and Boeing management and certification staff decided. Canon 4 pulled managers toward holding schedule and cost, while Canons 1 and 2 required acting on a credible hazard raised by those competent to judge it. Management could have halted the rollout and let engineers fix MCAS, yet the mistrim concern was treated as no "real requirement violation" (U.S. House Committee on Transportation and Infrastructure, Sept. 2020, pp. 109-111). Canon 1 outranks Canon 4 here, and in any life-critical system, because loyalty to an employer cannot extend to inaction on a known hazard.

**Issue 2: Regulatory independence.** The flying public and pilots were primary stakeholders, and FAA officials and Boeing employees acting as FAA representatives decided. Those representatives served Boeing (Canon 4) and the public (Canon 1) at once, and the FAA's reliance on Boeing's analysis depended on complete reporting (Canon 7), with review focused on changed areas (U.S. DOT OIG, Feb. 23, 2021, pp. 5-7, 10-14). Canon 1 and independence outrank convenience: the FAA could streamline routine reviews but not delegate verification of the hazards the safety case rested on.

**Issue 3: Commercial pressure and disclosure.** Pilots, passengers and airlines relied on what Boeing disclosed, and Boeing management and FAA officials decided. Canon 7 required honest, complete statements, while Canon 4 favored protecting a selling point: that existing 737 pilots could fly the MAX without simulator training. Pilots were left with manuals and alerts that did not match the aircraft's behavior (U.S. DOT OIG, Feb. 23, 2021, p. 24). Canons 1 and 7 outrank Canon 4, again universally for life-critical systems.

Across all three, no one owned how MCAS, the alerts and pilot behavior interacted, and the NTSB warned that the same process still certified other aircraft (NTSB, ASR-19-01, Sept. 19, 2019), so the precedent matters.

## Resolution, Practical Constraints, and Prevention

### Resolution

1. **Management** should have halted the rollout until repeated MCAS activation was tested with a realistic erroneous-AOA failure and the combined alerts, and escalated the concern beyond the program.
2. **The FAA** should have independently verified the assumptions behind the hazard classification (single-sensor dependence, prompt pilot response) instead of accepting an analysis whose key premise was untested.
3. **Boeing** should have described MCAS and its failure behavior in manuals and training, and refused to let the goal of avoiding simulator training narrow the safety analysis.

### Practical constraints

| Constraint | Effect |
| --- | --- |
| Organizational pressure and job security: refusing to certify could end a career | Reduces individual blame and capacity, not the organization's responsibility, since management created the pressure |
| Regulatory ambiguity: delegation blurred responsibility, and human-error guidance dated to 1988 | Reduces blame for following the standard; the duty to look beyond it remains |
| Information silos: engineers lacked full visibility of MCAS risk | Reduces capacity; documenting and escalating concerns stayed feasible |
| Hierarchical norms and reuse of unchallenged assumptions | Reduces blame somewhat, but managers set the norms |
| Global certification: assuming other regulators would catch problems | Diffuses responsibility without removing it |

The strongest constraint is organizational pressure combined with delegation, which directly limited individual capacity. It reduces blame on individual engineers but not on executives and regulators, who held the authority to pause the program. What remained feasible for individuals was to document concerns, escalate through every channel and refuse to sign off on untested work.

### Avoiding the problems

| Level | Strategy |
| --- | --- |
| Individual | Ethics training on employer loyalty versus public safety, documentation practice and outside professional networks |
| Organizational | Independent safety boards with authority to halt certification, cross-team transparency, incentives for long-term safety and whistleblower protection |
| Systemic | Less delegation of safety-critical findings to the manufacturer, updated human-factors guidance, coordinated international certification and norms that keep safety from being a competitive disadvantage |

These levels reinforce one another: training helps an engineer raise a concern, but only an organization that listens and a regulator that verifies keep it from being overruled.

## Conclusion

The MAX crashes show that a system can satisfy every requirement and still be unsafe. Each failure traced here (a classification built on untested pilot behavior, certification that relied on the manufacturer's analysis, and commercial pressure that limited disclosure) was a decision made upstream of the hardware. The ethical question is not whether an actor complied but whether the actor owned the risk. Public safety must outrank employer loyalty and schedule; constraints reduce individual blame but do not excuse those who created them; and prevention requires prepared engineers, organizations that can stop a program, and regulators that verify. For engineers entering practice, a compliant design is the starting point, and someone must own how the pieces behave together.

## References

- Bourne, L. (2006). Project relationships and the Stakeholder Circle. Course lecture material, MAE 4300, Aug. 25, 2026.
- Luegenbiehl, H. C., & Clancy, R. (2017). *Global Engineering Ethics*. Butterworth-Heinemann.
- Madhavan, G. (2024). *Wicked Problems: How to Engineer a Better World*. W. W. Norton & Company.
- National Transportation Safety Board. (Sept. 19, 2019). *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance* (Safety Recommendation Report ASR-19-01).
- U.S. Department of Transportation, Office of Inspector General. (Feb. 23, 2021). *Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*.
- U.S. House Committee on Transportation and Infrastructure. (Sept. 2020). *The Design, Development & Certification of the Boeing 737 MAX*.
