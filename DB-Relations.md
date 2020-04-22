# DB structure

## Primary tables
- Species
- NonPhysicalSpecies
- Reactions
- Networks

## Secondary tables
- Author
- Bot
- Literature
- trans (energy transfer model)
- L-J (Lannard-Jones coefficients)
- freq (frequency scaling factor)
- en_corr (energy corrections)
- levels (levels of theory)
- ess (electronic structure software)

## Association tables
Advantages of association tables: many-to-many, facilitates queries
- author_species
- author_npspecies
- author_reactions
- author_networks
- reviewer_species
- reviewer_npspecies
- reviewer_reactions
- reviewer_networks
- bot_species
- bot_npspecies
- bot_reactions
- bot_networks
- literature_species
- literature_npspecies
- literature_reactions
- literature_networks
- species_reactions
- reactions_networks
- levels_species (important for querying be level)
- ess_species

## Pointer hierarchy (connections w/o association tables)
- Species: trans, L-J, freq, en_corr