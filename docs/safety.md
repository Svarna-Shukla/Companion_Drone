# Safety plan

**Status:** Initial hazards and controls. Review with a qualified adult / lab supervisor before physical testing.

## Non-negotiable rules
- No propellers during bench electronics, firmware, or failsafe testing.
- Never arm motors indoors or near people.
- Use a dedicated flight controller for stabilization; do not substitute an AI model, phone, or wearable MCU.
- Maintain a tested manual override and a conservative loss-of-link failsafe.
- Do not test autonomous following until manual flight, geofencing / operating boundaries, and emergency procedures are reviewed.
- Follow local aviation rules, site restrictions, and manufacturer guidance.
- Keep bystanders outside the test area; do not fly over people, roads, or crowds.
- Do not test near airports or other restricted airspace.

## Battery handling
- Use only a compatible balance charger and the correct battery settings.
- Inspect LiPo packs for swelling, punctures, damaged leads, or abnormal heat; do not use damaged packs.
- Charge on a nonflammable surface, in an appropriate LiPo safety bag / fire-safe area, while supervised.
- Never leave charging unattended or charge near combustible materials.
- Store and transport batteries according to manufacturer guidance.

## Initial hazard register

| Hazard | Initial mitigation | Evidence needed |
|---|---|---|
| Unexpected motor start | Props removed; disarm checks; supervised setup | Bench checklist |
| Loss of command link | Defined timeout and safe-state behavior | Repeated link-loss tests |
| Wearable false gesture | Neutral state, confirmation / debounce, bounded commands | False-positive testing |
| Battery fire / damage | Correct charger, inspection, safe storage | Battery procedure |
| Propeller injury | No-prop bench work; controlled flight area | Pre-flight checklist |
| AI / phone fault | Keep AI outside stabilization and motor-control loop | Architecture review |
| Following collision | No autonomous following until perception and stopping distance are validated | Formal test plan |

## Emergency response
Stop testing, disarm if safe, move people away, and follow the lab's emergency procedures. For a battery incident, do not handle a hot, smoking, or burning pack; alert the supervisor and follow the site's fire-response plan.
