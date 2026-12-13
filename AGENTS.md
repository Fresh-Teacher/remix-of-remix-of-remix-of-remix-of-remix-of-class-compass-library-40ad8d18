<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `get_connector_setup_url` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Imported application
- Keep the imported library, radio, and television route files on TanStack Start with the target framework versions pinned; this preserves navigation and deployment compatibility.
- Preserve hosted catalog and media URLs and asset pointers; these keep the large public library out of route bundles.
- Keep public document streaming allowlisted and movie credentials server-only; callers must not access private data or arbitrary URLs.
- Keep build-only utilities under scripts and never import them from runtime routes; they use Node-only APIs.
- Keep Google classification as a read-only utility under scripts; audit matching requires a supplied real audit and proposed placements must not imply live integration.
- Keep reviewed document integrations in emitted static overlays, merged by URL at listing/search/detail boundaries; preserve hosted catalogs and original source records, and send unsupported or conflicting subjects to mixed shelves.
- Generate all Google class overlays with scripts/build-class-integrations.py against the supplied audit; validate every destination against real manifests before writes so repeat runs remain safe and deterministic.
- Load all emitted overlays as static URL assets, and allowlist overlay-only level/general repositories separately from hosted repositories; this preserves catalog ownership and prevents dead fallback destinations.
- Use documentTypeLabel for gallery and global-search type filtering, while retaining documentExtension for real file formats; provider labels must not alter download MIME handling.
- Emit Sharebility overlays with scripts/integrate-sharebility.py and a provider filename prefix; this prevents overwriting Google overlays and keeps unsupported links in the audit for review.
- Keep public download-manager URL recognition in library-download-links.ts; sharing it between visibility and streaming avoids hidden extensionless records without introducing circular imports.
- Emit Asbat overlays with scripts/integrate-asbat.py using the shared conservative provider classification and an asbat- prefix; validate source matches and real destinations without changing hosted catalogs or other providers.
- Emit remaining Beta providers with scripts/integrate-remaining-beta.py, staging all providers before writes and using separate alphanumeric provider prefixes; this preserves source catalogs and prevents partial validation rollouts.
- Verify batch audits against regenerated overlay bytes and keep provider regression tests in src/test; this prevents stale summaries from becoming integration evidence.
