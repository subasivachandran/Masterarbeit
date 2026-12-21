# Process-induced deformation in fusion-bonded hybrid components

My master's thesis investigated how heating and cooling during joining affect the bonding of steel and fibre-reinforced polymer components. The work combined experiments with finite element analysis in Abaqus. This repository contains the plate models and a steel bending model used to study parts of that problem.
Then the results were used in the seat cross-member of a Toyota Camry car model for analyzing the crash behavior and improve the crashworthiness.

## Model guide

Each Abaqus/CAE database has a matching journal. The journal links below open as text on GitHub, so you can follow the modelling decisions without installing Abaqus.

| Abaqus database | What to inspect | Journal |
| --- | --- | --- |
| `Steelplate.cae` | Steel cooling model, thermal properties and heat exchange with the surroundings | [Steel](Steelplate.jnl) |
| `CFRPplate.cae` | Composite plate variants and the interface with the support plate | [Composite](CFRPplate.jnl) |
| `Supportplate.cae` | Support conditions and alternative layer configurations | [Support](Supportplate.jnl) |
| `Hybridplaterevised.cae` | Combined plate model, interface definitions and thermal and mechanical steps | [Hybrid](Hybridplaterevised.jnl) |
| `3pointBending_Steel.cae` | Three-point bending setup for a steel specimen | [Bending](3pointBending_Steel.jnl) |

## Suggested review path

1. Start with the steel and composite models. Compare the conductivity, specific heat and initial temperature definitions.
2. Open the support model to see how the contact layers are represented. Then inspect the constraints and interactions in the hybrid model.
3. Review the bending model separately. It addresses mechanical response under load, while the cooling models track the evolving temperature field.

## Working with the files

Open a copy of the selected `.cae` file in a compatible Abaqus/CAE release. The journals record Abaqus 2017 sessions and include intermediate edits, local paths and job messages. Review the active model and job settings before running a new analysis.

The repository contains five databases and their journals. Solver output databases, experimental measurements and the full vehicle model are outside this collection.
