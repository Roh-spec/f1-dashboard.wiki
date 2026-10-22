# Contributing

Contributions of all sizes are welcome.

## Workflow

1. Fork the repository.
2. Create a branch: `git checkout -b feature/short-description`
3. Make your change and run `streamlit run app.py` to check the pages you touched.
4. Commit with a clear message.
5. Open a Pull Request describing *what* changed and *why*.

## Code conventions

- Keep **network access in `sessions.py`**; pages and chart modules should call helpers, not APIs directly.
- Cache expensive calls with `@st.cache_data` and a sensible TTL.
- Handle missing data gracefully (empty frames, missing channels, older seasons) rather than raising.
- Keep styling in `ui.py` so the design system stays consistent.
- Prefer small, focused functions and descriptive names.

## Adding a page

1. Create `pages/6_Your_Page.py`.
2. In `app.py`:
   - create it with `st.Page("pages/6_Your_Page.py", title=..., url_path=...)`
   - add it to the list passed to `st.navigation(...)`
   - add it to `route_map` (the key is the label shown in the top bar)
   - add its `url_path` to `url_to_index` with its position in the bar
3. In `ui.render_topbar`, add the same label to the `options` list and a matching [Bootstrap icon](https://icons.getbootstrap.com/) name to `icons`. The two lists must be the same length, and the order must match `url_to_index`.

Watch the labels: the top bar uses **"Driver Compare"** while the page title is "Driver Comparison". The label in `options` must match the key in `route_map` exactly, or navigation will not work.

## Keeping the docs accurate

If you change an analysis constant or formula (for example the 0.055 s/lap fuel adjustment or the 0.7 s cliff threshold), update the parameter table in [Analysis Methodology](Analysis-Methodology) in the same pull request.

## Testing checklist

- Try a modern season (e.g. 2024) and an older one (e.g. 2012)
- Try a sprint weekend and a standard weekend
- Try a race with no weather data
- Confirm the app still loads with an empty cache

## Good first issues

Pick anything from the [Roadmap](Roadmap), such as dynamic calendar handling, or moving CSS out of `ui.py` into `assets/styles.css`.

## Licensing of contributions

By contributing you agree your work is released under the project's [MIT License](https://github.com/Roh-spec/f1-dashboard/blob/main/LICENSE).