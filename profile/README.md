<p align="center">
  <img src="assets/PlaceAuth-Press-Kit/png/horizontal/placeauth-horizontal-lowercase-paper-transparent-600x167-crop.png" alt="PlaceAuth Foundation" width="500">
</p>

# A common language for machines and places

**PlaceAuth Foundation, Inc.** is a Florida nonprofit corporation that stewards the open-source PlaceAuth project and the **Spatial Policy Protocol (SPP)**. We develop the protocol, publish reference software and support independent research into how autonomous systems interpret local rules.

[Foundation website](https://placeauth.org/) · [SPP 0.1](https://github.com/placeauth/spatial-policy-protocol) · [v0.3.0 Experimental Preview](https://github.com/placeauth/spatial-policy-protocol/blob/main/docs/releases/SPP-0.3.0-experimental-preview.md) · [Apache 2.0](https://github.com/placeauth/spatial-policy-protocol/blob/main/LICENSE)

## How SPP works

A delivery robot can navigate a corridor. How does it know which speed limit applies there, and what happens when the rule changes?

1. **The place defines the rules.** A facility publishes requirements for a location, such as a corridor speed limit.
2. **The system provides evidence.** An evaluator checks whether the robot can meet those requirements.
3. **The evaluator produces an operating profile.** The profile records whether the robot may operate in that context and under which restrictions. A policy change can trigger revalidation.

The protocol describes the decision. The integrating system is responsible for applying it.

## Explore the projects

| If you want to… | Start here |
| --- | --- |
| Understand the design | [From Permission to Admission](https://github.com/placeauth/spatial-policy-protocol/blob/main/docs/whitepaper.md) |
| Implement SPP or run the reference software | [Specification, schemas and examples](https://github.com/placeauth/spatial-policy-protocol) |
| Compare an independent implementation against shared test cases | [SPP Conformance Toolkit](https://github.com/placeauth/spp-conformance-toolkit) |
| Discuss a research question | [SPP Research Working Group](https://github.com/placeauth/spp-research) |

## Research and independent review

The [research agenda](https://github.com/placeauth/spp-research/blob/main/RESEARCH-AGENDA.md) asks where independent implementations disagree and what happens when authorization changes during a task. Research scoping is open. Acceptance of original contributions is [on hold pending independent review arrangements and required checks](https://github.com/placeauth/spp-research/blob/main/ACTIVATION.md).

For protocol feedback, use the [technical peer-review guide](https://github.com/placeauth/spatial-policy-protocol/blob/main/docs/review/README.md). A reproducible example, the result you expected and the result you observed are especially useful.

## What we have tested

- **ROS 2 / Nav2** — An operating profile changed a running navigation task’s speed limit from 1.0 to 0.5 m/s under one active goal.
- **Open-RMF** — A stationary test robot offered a delivery bid when admitted and withheld it when denied. The test did not exercise physical dispatch or degraded operation.
- **Facility access** — A reference adapter rejected invalid, stale and wrong-place profiles in software. Physical doors and vendor systems were outside the test.

See the [reference implementation and validation evidence](https://github.com/placeauth/spatial-policy-protocol). SPP 0.1 is experimental and pre-standardization. These results establish neither production safety nor certification. Testing with external projects implies no affiliation, endorsement or adoption.

## Governance and independence

The Board of Directors oversees the Foundation. See the [Board and officer roster](https://github.com/placeauth/governance/blob/main/BOARD.md) and [governance framework](https://github.com/placeauth/governance). Corporate appointments confer no maintainer, reviewer or working group role. Research findings do not change the specification. Normative changes follow the [SPP change process](https://github.com/placeauth/spatial-policy-protocol/blob/main/docs/governance/spp-change-process.md), including independent technical review and explicit Foundation approval. Conflict disclosure and recusal requirements remain in effect.

[PlaceAuth Technologies, Inc.](https://placeauth.com/) is a separate commercial company. The Foundation stewards the open protocol independently.

## Contact

[General inquiries](mailto:hello@placeauth.org) · [Standards and interoperability](mailto:standards@placeauth.org) · [Security reports](mailto:security@placeauth.org)

<sub>Florida nonprofit incorporation alone does not establish federal tax-exempt status. Certain technologies described by PlaceAuth are patent pending.</sub>
