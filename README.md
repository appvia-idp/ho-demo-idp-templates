# IDP Templates

This repository holds **automation templates** for the Developer Portal (Backstage). Templates are organised by **team** so that ownership is clear and each team can contribute and maintain their own templates.

- **Local development:** Use this folder as `HO_IDP/idp-templates/` alongside the main portal repo.
- **Production:** This repo is pushed to its own GitLab project and can be cloned or referenced by the portal (e.g. via catalog locations or a mounted path).

---

## Repository structure

```
idp-templates/
├── Templates/
│   ├── CICD/          # CICD team templates
│   ├── promon/        # promon team templates
│   ├── AMT/           # AMT team templates
│   ├── ingress/       # ingress team templates
│   ├── Identity/      # Identity team templates
│   └── support/       # support team templates
├── README.md
└── .gitignore
```

Each team folder under `Templates/` is the **owner** of the templates inside it. Add your template as a **subfolder** under your team’s directory.

---

## Adding a template

1. **Pick your team folder**  
   Use the folder that matches your team: `Templates/CICD`, `Templates/promon`, `Templates/AMT`, `Templates/ingress`, `Templates/Identity`, or `Templates/support`.

2. **Create a new folder** for your template (e.g. `Templates/CICD/my-pipeline/`).

3. **Required contents**
   - **`template.yaml`** – Backstage scaffolder template (API version, metadata, parameters, steps).  
     See [Backstage docs](https://backstage.io/docs/features/software-templates/) and existing templates in the main portal repo for the expected format.
   - **`skeleton/`** – Directory with the files that will be created when the template runs (referred to from `template.yaml`, e.g. `url: ./skeleton`).

   Example layout:

   ```
   Templates/
   └── CICD/
       └── my-pipeline/
           ├── template.yaml
           └── skeleton/
               ├── README.md
               └── ... (other files to scaffold)
   ```

4. **Naming**
   - Use a **unique** template name in `metadata.name` across the whole catalog (e.g. `cicd-my-pipeline` or `my-pipeline` if you’re sure it’s unique).
   - Folder name can match the template name or be a short slug (e.g. `my-pipeline`).

5. **Submit via Merge Request**
   - Create a **feature branch** from `main`.
   - Add or change only the files for your template under your team folder.
   - Open a **Merge Request** to `main`.
   - CI/CD will run (tests, validation if configured).
   - After **approval** and **CI passing**, the MR is merged to `main`.  
   Once merged, the new or updated template is available for the portal to use (according to how the portal is configured to load this repo).

---

## Approval and CI/CD

- **Flow:** Feature branch → Merge Request → CI runs (e.g. template validation, tests) → Approval → Merge to `main`.
- **Who approves:** As per your GitLab MR approval rules (e.g. CICD or platform team).
- **Result:** Only templates on `main` (or the branch the portal points at) are considered “approved” and used by the portal.

Ensure your GitLab project has:
- MR approval rules for the target branch.
- CI pipeline that validates or tests template changes so nothing broken is merged.

---

## Using this repo with the Developer Portal

- **Local:** In the main portal repo, point catalog locations at this folder (e.g. `../../idp-templates/Templates/<team>/<template-name>/template.yaml`) or mount `idp-templates` and use the same paths inside the container.
- **GitLab:** Push this repo to GitLab. The portal can then either:
  - Clone this repo and use **file** catalog locations, or
  - Use **url** catalog locations to each `template.yaml` (e.g. raw URL to the file on `main`).

The portal’s `app-config.yaml` (or production override) must include the chosen locations so Backstage loads these templates.

---

## Team ownership

| Folder        | Owner   |
|---------------|---------|
| `Templates/CICD`    | CICD team   |
| `Templates/promon`  | promon team |
| `Templates/AMT`     | AMT team    |
| `Templates/ingress` | ingress team |
| `Templates/Identity`| Identity team |
| `Templates/support` | support team |

Place your template only under the folder for the team that owns and maintains it. This keeps ownership clear and lets the portal and users see who is responsible for each automation.
