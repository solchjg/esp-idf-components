# CLAUDE.md

Reusable ESP-IDF v6 components, used by `solchjg/tdisplay-s3-webserver`, `solchjg/tdisplay-s3-amoled` and `solchjg/LoRa` as the submodule `shared/`. `README.md` has the component table, the rules every component keeps and how projects use them: read its "Rules every component keeps" before changing anything.

## Checks

```bash
ruff check .
pytest tests/host -q                          # pure cores, with the host compiler
pytest tests/host/test_portal.py -q           # one component
cd examples/build_all && idf.py set-target esp32s3 && idf.py build    # IDF v6.0.2
```

CI runs them on every push to `main` and every pull request.

## When changing a component

- Keep new logic in its pure core, with a host test. A bug fix starts with the failing test.
- Update its row in the README table, including its Kconfig options and "Also needs", and bump `version` in its `idf_component.yml`.
- The projects pin a commit: after the merge, bump `shared/` in each project that needs the change. Changing a call's signature or a Kconfig default affects all of them.
- "FSD §n" and requirement IDs in comments refer to the FSD of the project the component was built for, not to a file here.
- This repository is public: no real credentials, addresses or network names, in tests either.
