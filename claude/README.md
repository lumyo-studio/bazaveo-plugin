# Bazaveo for Claude

Gift ideas and buying advice for everyday products: toys, board games, headphones, speakers, gadgets, coffee machines, air fryers and skincare. For each product, Bazaveo gives the flaw the photo does not show, with its source.

- **Skill** `gift-ideas-and-buying-advice`: finds a gift, compares two or three products, lists what to check before buying.
- **Connector** `https://bazaveo.com/mcp`: 8 read-only tools, no account and no key.

Ask, for example: "a gift for an 8-year-old", "compare the JBL Go 5 and the Bose SoundLink Flex 2 for the beach", "what should I check before buying this coffee machine?"

Bazaveo shows no prices and takes no orders. The selection is short, and made for shoppers in France. Product sheets are in French; Claude answers in your language.

## Data

The connector receives only the words searched, the recipient's age for a gift, the aisle and product ids. A search word that finds no product may be kept for up to 12 months, without account or IP address. [Privacy policy](https://bazaveo.com/en/privacy/).

## Help and license

[Documentation and help](https://bazaveo.com/connecter-claude/). Published by Lumyo Studio. MIT for the files of this folder; product sheets and photos on bazaveo.com are not covered.
