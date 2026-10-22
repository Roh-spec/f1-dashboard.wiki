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
2. Register it in `app.py` with `st.Page(...)` and add it to `st.navigation`, `route_map`, and `url_to_index`.
3. Add it to the top bar in `ui.py`.

## Testing checklist

- Try a modern season (e.g. 2024) and an older one (e.g. 2012)
- Try a sprint weekend and a standard weekend
- Try a race with no weather data
- Confirm the app still loads with an empty cache

## Good first issues

Pick anything from the [Roadmap](Roadmap), such as dynamic calendar handling, or moving CSS out of `ui.py` into `assets/styles.css`.

## Licensing of contributions

By contributing you agree your work is released under the project's [MIT License](https://github.com/Roh-spec/f1-dashboard/blob/main/LICENSE).