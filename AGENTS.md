<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Client gallery rendering uses five-image batches and removes only consecutively passed top images; this keeps large galleries responsive while preserving original indexes for lightbox and downloads.
- Store each uploaded original separately from its compressed preview; gallery/admin displays prefer the preview with an original fallback, while individual and ZIP downloads always use originals.
