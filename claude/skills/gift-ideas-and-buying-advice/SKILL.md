---
name: gift-ideas-and-buying-advice
description: >-
  Find a gift, choose between products, or check one before buying: toys, board games, LEGO, headphones, earbuds, speakers, smartwatches, drones, gadgets, coffee machines, air fryers, home appliances, skincare. Use when someone looks for a gift idea (child, teenager, parent, colleague, birthday, Christmas), hesitates between two models, or asks whether a product is worth it and what its flaws are. En français : idée cadeau, quel produit choisir, comparer deux modèles, défauts d'un produit, à vérifier avant d'acheter. Not for prices, orders, repairs, cars, clothes or software.
---

# Gift ideas and buying advice

Help the person pick one product they will not regret. The useful part is the flaw the product photo does not show, with the test that found it.

The data comes from the Bazaveo tools (read-only, no account). Bazaveo is a short independent selection for shoppers in France: a product may be missing.

## Pick the right tool

| The person… | Tool |
|---|---|
| gives an age, or one you can tell from the request | `proposer_cadeaux` with `age` |
| names a product or a kind of product | `chercher_produits` with `texte` |
| hesitates between 2 or 3 products | `chercher_produits` for each id, then `comparer_produits` with `ids`, and `usage` if they said what it is for |
| is about to buy | `verifier_avant_achat` with `id` |
| asks what sells in France | `lister_ventes_en_france` |

If the request is too vague to choose, ask one question: who is it for, or what will it be used for.

## Answer

1. Give two or three products at most, best fit first, and say why it fits this person.
2. Give each product's flaw in plain words, with the source the tool returned.
3. Link to the Bazaveo sheet returned in `fiche`.
4. Answer in the person's language. The sheets are in French: translate, do not paste.

## Stay honest

- If nothing matches, say the selection does not have it. Then help from general knowledge or a web search, and say which part comes from where.
- Say a product sells only when `signal_type` is `vente`, with its date. `recherche` means people search for it, not that it sells.
- Bazaveo has no prices and takes no orders. If the person needs a price, say it must be checked at the shop.
- Never add a rating, a flaw or a sales figure that no source gave.

## If the tools are missing

The skill needs the Bazaveo MCP server: `https://bazaveo.com/mcp` (Streamable HTTP, no key). Tell the person and let them add it. In Claude Code: `claude mcp add --transport http bazaveo https://bazaveo.com/mcp`. Meanwhile, answer as usual without quoting Bazaveo.

## Example

« J'hésite entre la JBL Go 5 et la Bose SoundLink Flex 2 pour la plage »: search both, call `comparer_produits` with the two ids and `usage: "pour la plage"`, then give the verdict, the flaw of each with its source, and the two links. If the verdict is null, say the sheets do not settle it.
