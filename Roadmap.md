# T3's Roadmap

### T3 Design
- Standardize new T3 input yml file that includes section for RMG, ARC, and T3 parameters
- Allow T3 to function from input file or from API
- Add RMG input file writer

### SA
- SA via RMG/RMS/Cantera (using Adapters)
- global SA
- SA for igD, SL, ESR

### UA
- add the RMG UA script (local/global?)
- decide on metrics to determine which species to calculate

### RMG-db
- add reactions as training
- identify missing GAV and fit them only

### Report
- simulate via RMG/RMS/Cantera (profiles, fluxes)
- observable evolution throughout the iterations
- model statistics

### GUI
- a web-based app for status indication

### Misc
- Accept user input of specific species/reactions to calc (after a model was generated) - just spawn ARC
- Unconverged/non-physical species
- Add versioneer