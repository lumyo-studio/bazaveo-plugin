# Bazaveo

The flaw the photo does not show, with its source: independent product sheets for shoppers in France, gift ideas by age, comparisons, a check-before-you-buy list, and dated sales signals when one was recorded. No prices.

- Server: `https://bazaveo.com/mcp` (remote HTTPS, Streamable HTTP)
- 8 read-only tools: `chercher_produits`, `proposer_cadeaux`, `lister_ventes_en_france`, `comparer_produits` (verdict for a stated use), `verifier_avant_achat`, `lire_fiche_produit`, `lister_selection`, `lister_rayons`.
- Every answer carries Bazaveo's own data: the flaw the photo does not show and its source, what cited tests from other sites say (or the product page when nobody tested it), and a dated sales signal when one was recorded. A rise in searches is shown as interest, never as sales.
- No account and no key.
- Documentation: https://bazaveo.com/connecter-claude/
- Publisher: Lumyo Studio, https://bazaveo.com

## Install

- Claude Code, skill and connector: `claude --plugin-dir ./bazaveo-plugin/claude` after cloning this repository
- Skill alone, any agent that reads `SKILL.md`: `npx skills add lumyo-studio/bazaveo-plugin`
- Antigravity: `agy plugin install https://github.com/lumyo-studio/bazaveo-plugin`
- Gemini CLI: `gemini extensions install https://github.com/lumyo-studio/bazaveo-plugin`
- Any other MCP client: add the server URL above as a remote (Streamable HTTP) MCP server.

## Skill

`skills/gift-ideas-and-buying-advice` tells the assistant which tool fits a request (gift, comparison, check before buying) and how to answer: two or three products, the flaw with its source, the link. It works without naming Bazaveo.

## Claude package

`claude/` is the folder submitted to the Claude plugin directory. Its skill is a copy of `skills/gift-ideas-and-buying-advice`; this must print nothing. The directory refuses commands, install steps and settings file names in that folder, so they belong in this README only:

    diff -r skills/gift-ideas-and-buying-advice claude/skills/gift-ideas-and-buying-advice

## License

MIT for the files of this repository. Product sheets and photos on bazaveo.com are not covered.

## OpenAI (ChatGPT directory) package

`openai/` holds the Agent Plugins package submitted in the OpenAI Platform dashboard: `plugin.json` (listing, 5 positive and 3 negative review cases, release notes), `mcp.json`, the onboarding skill and the icon. Build the ZIP from inside the folder so `plugin.json` sits at the ZIP root:

    cd openai && zip -r ../bazaveo-openai-1.1.1.zip plugin.json mcp.json skills assets

The demo video URL and reviewer details are entered in the dashboard, not in the package.
