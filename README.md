# Awesome Engineering Digital Twins [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source software, standards and communities for building digital twins of electrical, energy and engineering systems.

Most digital twin demos are 3D dashboards. A twin you can trust and reuse also needs physics or behavior models, data models and interfaces that let other twins connect to it. This list is organized by those layers, so you can assemble a twin from open parts: pick a model engine, a co-simulation layer, a data model and a viewer.

**What qualifies:** open-source and active within the last two years. Each entry must do one of three things: model the behavior of a physical engineering system, connect such models, or describe or present them. Projects that are only dashboards, or only mention "digital twin" in a README, are left out.

## Contents

- [Standards and Data Models](#standards-and-data-models)
- [Twin Platforms and Middleware](#twin-platforms-and-middleware)
- [Power Systems](#power-systems)
  - [Steady State, Distribution and Optimization](#steady-state-distribution-and-optimization)
  - [Dynamics, EMT and Real-Time](#dynamics-emt-and-real-time)
  - [Grid Operations and Control](#grid-operations-and-control)
- [Energy System Models](#energy-system-models)
- [Renewables and Storage Assets](#renewables-and-storage-assets)
- [Buildings and Districts](#buildings-and-districts)
- [Data Centers](#data-centers)
- [Co-Simulation and Modeling Languages](#co-simulation-and-modeling-languages)
- [Multiphysics and Mechanical Simulation](#multiphysics-and-mechanical-simulation)
- [3D, Geospatial and Visualization](#3d-geospatial-and-visualization)
- [Initiatives and Communities](#initiatives-and-communities)
- [Related Lists](#related-lists)

## Standards and Data Models

- [FMI Standard](https://github.com/modelica/fmi-standard) - Functional Mock-up Interface, the common format for exchanging and co-simulating dynamic models (FMUs).
- [OpenUSD](https://github.com/PixarAnimationStudios/OpenUSD) - Universal Scene Description, for composing 3D scenes from layered sources. It is the basis of SimReady assets.
- [DTDL](https://github.com/Azure/opendigitaltwins-dtdl) - Digital Twins Definition Language, for describing twin properties, telemetry and relationships.
- [Brick Schema](https://github.com/BrickSchema/Brick) - Uniform semantic metadata schema for buildings and their equipment.
- [Eclipse ESMF SDK](https://github.com/eclipse-esmf/esmf-sdk) - Tooling for SAMM aspect models, the semantic models used by Catena-X and AAS submodels.
- [CIMpy](https://github.com/sogno-platform/cimpy) - Import and export of CGMES / IEC 61970 CIM grid models.
- [CoMPAS OpenSCD](https://github.com/com-pas/compas-open-scd) - Editor for IEC 61850 substation configuration (SCL) files.
- [Eclipse Thingweb node-wot](https://github.com/eclipse-thingweb/node-wot) - Implementation of W3C Web of Things Thing Descriptions for describing and connecting devices.

## Twin Platforms and Middleware

- [Eclipse Ditto](https://github.com/eclipse-ditto/ditto) - Domain-agnostic framework for device twins with state, events and APIs.
- [Eclipse BaSyx Java Server SDK](https://github.com/eclipse-basyx/basyx-java-server-sdk) - Reference implementation of Asset Administration Shell (AAS) servers and registries.
- [Eclipse BaSyx Python SDK](https://github.com/eclipse-basyx/basyx-python-sdk) - AAS implementation in Python.
- [FA³ST Service](https://github.com/FraunhoferIOSB/FAAAST-Service) - Fraunhofer tools for running AAS-based digital twins.
- [AASX Package Explorer](https://github.com/eclipse-aaspe/package-explorer) - Viewer and editor for AAS packages.
- [OpenTwins](https://github.com/ertis-research/opentwins) - Platform for composite digital twins with 3D, ML and FMU-based simulation.
- [DTaaS](https://github.com/INTO-CPS-Association/DTaaS) - Digital Twin as a Service, for building, running and sharing twins and their assets.
- [WLDT](https://github.com/wldt/wldt-core-java) - White Label Digital Twin framework library.

## Power Systems

### Steady State, Distribution and Optimization

- [pandapower](https://github.com/e2nIEE/pandapower) - Power flow, short circuit and state estimation built on pandas.
- [PyPSA](https://github.com/PyPSA/PyPSA) - Power system analysis and optimization, from distribution to continental scale.
- [PowSyBl Core](https://github.com/powsybl/powsybl-core) - LF Energy framework for building power system software used by TSOs.
- [Power Grid Model](https://github.com/PowerGridModel/power-grid-model) - Fast Python/C++ engine for distribution grid calculations.
- [PowerModels.jl](https://github.com/lanl-ansi/PowerModels.jl) - Power network optimization formulations in Julia/JuMP.
- [PowerSimulations.jl](https://github.com/Sienna-Platform/PowerSimulations.jl) - Production cost and operations simulation for power systems.
- [Egret](https://github.com/grid-parity-exchange/Egret) - Tools for building power system optimization problems.
- [OpenDSSDirect.py](https://github.com/dss-extensions/OpenDSSDirect.py) - Python interface to an OpenDSS-compatible distribution simulation engine.
- [DSS-Python](https://github.com/dss-extensions/DSS-Python) - COM-like Python bindings for the DSS C-API engine.
- [GridLAB-D](https://github.com/gridlab-d/gridlab-d) - Agent-based distribution system simulator with end-use loads.
- [DiTTo](https://github.com/NatLabRockies/ditto) - Converter between distribution model formats.
- [PyDSS](https://github.com/NatLabRockies/PyDSS) - Python wrapper for OpenDSS with controllers and co-simulation hooks.
- [GridPACK](https://github.com/GridOPTICS/GridPACK) - Toolkit for parallel power grid simulation on HPC systems.

### Dynamics, EMT and Real-Time

- [DPsim](https://github.com/sogno-platform/dpsim) - Real-time power system simulator with power flow, dynamic phasors and EMT.
- [ANDES](https://github.com/CURENT/andes) - Transient stability simulation with symbolic model definitions.
- [PowerDynamics.jl](https://github.com/JuliaEnergy/PowerDynamics.jl) - Dynamic modeling of power grids in Julia.
- [OpenIPSL](https://github.com/OpenIPSL/OpenIPSL) - Library of power system component models in Modelica.

### Grid Operations and Control

- [Grid2Op](https://github.com/Grid2op/grid2op) - Testbed for sequential decision-making and RL agents in grid operation.
- [GridAPPS-D](https://github.com/GRIDAPPSD/GOSS-GridAPPS-D) - Standards-based platform for developing distribution operations applications.
- [OpenEMS](https://github.com/OpenEMS/openems) - Energy management system for storage, PV and EV charging.
- [VOLTTRON](https://github.com/VOLTTRON/volttron) - Distributed control and sensing platform for buildings and grid assets.
- [OpenSTEF](https://github.com/OpenSTEF/openstef) - Automated short-term forecasting pipelines for grid load.
- [SEAPATH](https://github.com/seapath/ansible) - Virtualization platform for digital substations (deployment playbooks).

## Energy System Models

- [oemof-solph](https://github.com/oemof/oemof-solph) - Model generator for energy system optimization (LP/MILP).
- [Calliope](https://github.com/calliope-project/calliope) - Multi-scale energy system modeling framework.
- [PyPSA-Eur](https://github.com/PyPSA/pypsa-eur) - Sector-coupled open optimization model of the European energy system.
- [Dispa-SET](https://github.com/energy-modelling-toolkit/Dispa-SET) - Unit commitment and dispatch model from the European Commission JRC.
- [OSeMOSYS](https://github.com/OSeMOSYS/OSeMOSYS_GNU_MathProg) - Long-term energy system planning model.
- [TESPy](https://github.com/oemof/tespy) - Thermal engineering systems (power plants, heat pumps, cycles) in Python.
- [tsam](https://github.com/FZJ-IEK3-VSA/tsam) - Time series aggregation to typical periods for energy models.
- [SAM](https://github.com/NatLabRockies/SAM) - System Advisor Model for performance and finance of renewable projects.
- [REopt.jl](https://github.com/NatLabRockies/REopt.jl) - Techno-economic optimization of distributed energy resources.

## Renewables and Storage Assets

- [pvlib python](https://github.com/pvlib/pvlib-python) - Photovoltaic system performance modeling.
- [PV Degradation Tools](https://github.com/NatLabRockies/PVDegradationTools) - Degradation models for PV modules.
- [OpenFAST](https://github.com/OpenFAST/openfast) - Whole-turbine and wind farm (FAST.Farm) multiphysics simulation.
- [ROSCO](https://github.com/NatLabRockies/ROSCO) - Reference open-source controller for wind turbines.
- [FLORIS](https://github.com/NatLabRockies/floris) - Controls-oriented wind farm wake model.
- [OpenOA](https://github.com/NatLabRockies/OpenOA) - Wind plant operational performance assessment.
- [PyBaMM](https://github.com/pybamm-team/PyBaMM) - Physics-based battery models in Python.
- [SLIDE](https://github.com/Battery-Intelligence-Lab/SLIDE) - Fast simulation of lithium-ion cell degradation.

## Buildings and Districts

- [EnergyPlus](https://github.com/NatLabRockies/EnergyPlus) - Whole-building energy simulation engine.
- [OpenStudio](https://github.com/NatLabRockies/OpenStudio) - SDK and tools around EnergyPlus and Radiance.
- [Modelica Buildings Library](https://github.com/lbl-srg/modelica-buildings) - Modelica models for building and district energy and control systems.
- [BOPTEST](https://github.com/ibpsa/project1-boptest) - Benchmark emulators for testing building control algorithms.
- [Alfalfa](https://github.com/NatLabRockies/alfalfa) - Web service for runtime interaction with building energy models.
- [OCHRE](https://github.com/NatLabRockies/OCHRE) - Residential building model for flexible loads and DERs.
- [ComStock](https://github.com/NatLabRockies/ComStock) - National-scale model of the U.S. commercial building stock.
- [BuildStockBatch](https://github.com/NatLabRockies/buildstockbatch) - Batch runner for building stock simulations.
- [BuildingMOTIF](https://github.com/NatLabRockies/BuildingMOTIF) - Toolkit for creating and validating semantic building models (Brick, 223P).
- [Honeybee Energy](https://github.com/ladybug-tools/honeybee-energy) - Energy simulation extension of Ladybug Tools.
- [URBANopt CLI](https://github.com/urbanopt/urbanopt-cli) - District-scale energy modeling workflows.
- [CityLearn](https://github.com/citylearn-project/CityLearn) - Gymnasium environment for demand response and energy coordination.
- [BuildingsBench](https://github.com/NatLabRockies/BuildingsBench) - Pretraining and benchmarking for building load forecasting.

## Data Centers

- [OpenDC](https://github.com/atlarge-research/opendc) - Datacenter simulation from workloads to IT power, batteries and carbon emissions.
- [ExaDigiT RAPS](https://github.com/ExaDigiT/RAPS) - Supercomputer power simulator that schedules or replays workloads and connects to FMU cooling models.
- [SustainDC](https://github.com/HewlettPackard/dc-rl) - Gymnasium environments for data center workload scheduling, cooling and battery control.
- [Sustain-LC](https://github.com/HewlettPackard/sustain-lc) - Benchmark for liquid cooling control, built on a Modelica model of the Frontier supercomputer.
- [OCP White Paper: Digital Twins for Data Centers](https://www.opencompute.org/documents/ocp-digital-twin-whitepaper-v1-2-final-pdf/) - Definitions, a level 0 to 5 maturity model, and a survey of relevant standards (2026, CC BY-SA 4.0).

## Co-Simulation and Modeling Languages

- [HELICS](https://github.com/GMLC-TDC/HELICS) - Co-simulation of transmission, distribution, communication and markets at scale.
- [mosaik](https://github.com/OFFIS-mosaik/mosaik) - Flexible smart grid co-simulation framework.
- [OpenModelica](https://github.com/OpenModelica/OpenModelica) - Modelica modeling, simulation and FMU export environment.
- [OMSimulator](https://github.com/OpenModelica/OMSimulator) - FMI and SSP based co-simulation engine.
- [Modelica Standard Library](https://github.com/modelica/ModelicaStandardLibrary) - Electrical, mechanical, thermal and fluid component models.
- [FMPy](https://github.com/CATIA-Systems/FMPy) - Simulate FMUs from Python.
- [PyFMI](https://github.com/modelon-community/PyFMI) - Load and interact with FMUs for model exchange and co-simulation.
- [PathSim](https://github.com/pathsim/pathsim) - Block-diagram dynamical system simulation in pure Python.

## Multiphysics and Mechanical Simulation

- [OpenFOAM](https://github.com/OpenFOAM/OpenFOAM-dev) - CFD toolbox, often used for airflow and thermal studies.
- [Elmer FEM](https://github.com/ElmerCSC/elmerfem) - Multiphysics finite element solver, including electromagnetics and heat transfer.
- [FreeFEM](https://github.com/FreeFem/FreeFem-sources) - PDE solver with its own modeling language.
- [Project Chrono](https://github.com/projectchrono/chrono) - Multibody and multiphysics dynamics.
- [Gazebo Sim](https://github.com/gazebosim/gz-sim) - Robotics simulator, useful for inspection robot twins.
- [NVIDIA Warp](https://github.com/NVIDIA/warp) - GPU-accelerated differentiable simulation in Python.
- [Open Industry Project](https://github.com/Open-Industry-Project/Open-Industry-Project) - 3D industrial automation simulation connected to PLCs.

## 3D, Geospatial and Visualization

- [CesiumJS](https://github.com/CesiumGS/cesium) - 3D globes and maps for geospatial twins.
- [iTwin.js](https://github.com/iTwin/itwinjs-core) - Library for infrastructure digital twins (BIM, CAD, reality data).
- [VoxCity](https://github.com/kunifujiwara/VoxCity) - Combines geospatial data, 3D city models and urban simulation.

## Initiatives and Communities

- [OCP Digital Twin Initiative](https://www.opencompute.org/projects/incubation-initiatives/digital-twin/) - Open Compute Project incubation effort on open, interoperable data center twins.
- [Eclipse Digital Twin](https://projects.eclipse.org/projects/dt) - Eclipse Foundation top-level project for IDTA reference implementations.
- [Industrial Digital Twin Association](https://industrialdigitaltwin.org/en/) - Organization behind the Asset Administration Shell.
- [Digital Twin Consortium](https://www.digitaltwinconsortium.org/) - Industry consortium with an open-source collaboration program.
- [LF Energy Landscape](https://github.com/lf-energy/lfenergy-landscape) - Map of open-source projects in the LF Energy foundation.
- [Open Energy Platform](https://github.com/OpenEnergyPlatform/oeplatform) - Platform for sharing open energy data and models.
- [openmod initiative](https://openmod-initiative.org/) - Community of open energy modelers.
- [DT Hub](https://digitaltwinhub.co.uk/) - Digital twin community run by Connected Places Catapult.
- [EDT Community](https://edt.community/) - Engineering Digital Twins research community.

## Related Lists

- [Awesome Digital Twins](https://github.com/edt-community/awesome-digital-twins) - General digital twin resources, papers and events.
- [Awesome Energy Models](https://github.com/rebase-energy/awesome-energy-models) - Python-based open energy models.
- [Awesome Civil Engineering](https://github.com/QuantumNovice/awesome-civil-engineering) - Civil engineering software and resources.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.
