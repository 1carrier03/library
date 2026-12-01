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
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Library app decisions
- Resolve account roles with a user-keyed query and surface lookup failures; tolerate missing auth display metadata. Why: a delayed role lookup or incomplete profile must not hide staff access silently or crash the library.
- Data access is client-side via the Supabase browser client; RLS (has_role 'librarian') enforces who can write. Why: session lives in the browser and policies are the real gate.
- First account to sign up becomes librarian (handle_new_user trigger); later accounts are members. Why: bootstraps staff without an admin screen.
- Loan availability is enforced by a DB trigger (check_loan_available) and read via book_availability() RPC. Why: members can't read others' loans.
- Overdue status is derived from due_at, never stored. Why: avoids scheduled jobs.
- Book covers and PDFs live in private buckets (book-covers, book-files); the app shows them through short-lived signed URLs; non-librarians can read only files referenced by a books row. Why: the workspace blocks public buckets. books.cover_url is an optional external image used when no cover_path exists.
- Complaints: anyone (anon included) may insert via the public /contact page; only librarians read/resolve them. Why: complaints must be possible without an account.
