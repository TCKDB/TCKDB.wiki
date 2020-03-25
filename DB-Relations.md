## DB relations:

### Species
- Author: many (Species) to many (Authors)
- Bot: many to one (optional)
- Literature: many to one (optional)
- trans: many to one (optional)
- L-J: many to one (optional)
- freq: many to one
- en_corr: many to one (optional)

### Reaction
- Author: many to many
- Bot: many to one (optional)
- Literature: many to one (optional)
- Species: many to many

### Network
- Author: many to many
- Bot: many to one (optional)
- Literature: many to one (optional)
- Reactions: many to many

### NonPhysicalSpecies
- Author: many (Species) to many (Authors)
- Bot: many to one (optional)