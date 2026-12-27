# Astronova

**Researching space-weather-aware resilience for FPGA systems.**

This project brings together environmental modeling, FPGA reference designs, and reproducible experiments to study how radiation conditions may affect computing systems—and how protection modes could respond.

This is an evolving research codebase, not a flight-qualified or production-ready system. Simulation results and model outputs should be interpreted within their documented assumptions and limitations.

## What we work on

- **Space-environment modeling** — Estimate atmospheric secondary-neutron environments across locations, altitudes, and time, including quiet cosmic-ray conditions, Ground Level Enhancements (GLEs), and Forbush Decreases. The model combines primary-particle spectra, geomagnetic transmission, and atmospheric response, with comparisons to neutron-monitor observations and published benchmarks.
- **FPGA protection-mode research** — Develop SystemVerilog reference designs for a systolic-array workload and compare SIMPLEX, dual modular redundancy (DWC), and triple modular redundancy (TMR) approaches. The controller explores in-fabric switching and a Dynamic Function eXchange (DFX) handover path.
- **Reproducible experiments** — Provide offline tools for fault-injection scheduling, exposure scenarios, warning replay, and comparison against independent numerical checks.

## Research boundaries

Astronova’s controller is a **reference baseline**, not a claim of radiation immunity. Its built-in fault injection targets user flip-flops; it does not emulate FPGA configuration-memory upsets. The environmental model’s atmospheric response includes a PARMA-derived effective kernel, and some altitude ranges are identified as model-based extrapolations. The research engine also documents what its simulations do not establish, including device characterization, power measurements, and complete hardware validation.

See the component documentation and technical reports for assumptions, validation evidence, and reproduction steps.

## Technology

Python · C++ · SystemVerilog · FPGA simulation and synthesis workflows · NMDB · OTSO · JAEA PARMA

## Contributing

We welcome research discussion, reproducibility feedback, and contributions to the models, experiments, documentation, and reference designs. Please review the relevant component’s methods and reproduction docs before proposing changes, and open an issue or pull request in [space-research](https://github.com/Astronova-Project-13/space-research).
