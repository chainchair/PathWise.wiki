# 

<img width="1495" height="1270" alt="deployment drawio" src="https://github.com/user-attachments/assets/380155e0-1bee-46cb-9f2a-26e7d8546eb3" />



## 
<img width="3385" height="1745" alt="component drawio" src="https://github.com/user-attachments/assets/d2ce0d09-ef8b-460b-a47c-5faa26471aa4" />


### 

<img width="1338" height="1744" alt="ERD drawio" src="https://github.com/user-attachments/assets/39517ea2-8737-4016-a074-74ef4addcd60" />

# Summary of changes
The Deployment Diagram was updated to represent a production-ready architecture instead of a local development setup. The new version separates the system into a Reverse Proxy (Nginx) for HTTPS and load management, a dedicated Django Application Server, a PostgreSQL database for production (with SQLite noted as a development fallback), an external object storage service for static and media files, and the OpenAI API as an external dependency. A .env / Secrets boundary was also added to illustrate secure management of API keys and credentials.

The Component Diagram was revised to explicitly show the interdependencies between Django applications and the underlying framework. It now depicts each app (home, users, initialSurvey, roadmap) with its internal modules (models, views, forms, templates), and includes arrows indicating how roadmap depends on initialSurvey, and initialSurvey depends on users. The diagram also clarifies how all apps interface with Django’s core services (ORM, Templates, and Auth) and external APIs, making maintenance easier.

Finally, the Data Model (ERD) was refined to align with the actual database schema implemented in the current codebase. The relationships were corrected to show proper one-to-one and optional connections between User, Profile, Survey, and Roadmap. Nullable foreign keys and on_delete behaviors were specified and timestamp fields (created_at, updated_at) were added to improve traceability. The ERD now reflects a normalized and consistent Django model structure.

# Deliverable 2 — Updated UML for current Django code

The following reflects the new **Django** structure from `PathWise-main.zip` (apps: **home**, **users**, **initialSurvey**, **roadmap**; project: **pathwise**).

---

## 1.1 Deployment Diagram (UML)
- **User Device:** Browser over **HTTPS**.
- **App Server:** *Python 3.10–3.12, Django 5.x, Django ORM, Django Templates, python-dotenv, openai 1.x.* Project **pathwise** with apps *home, users, initialSurvey, roadmap*.
- **Database:** *SQLite* (default in `settings.py`).
- **External Service:** *OpenAI API* (chat completions used in `roadmap.views`).
- **Config:** `OPENAI_API_KEY` read from `.env` in `pathwise/settings.py`.


---

## 1.2 Component Diagram (UML) + module descriptions

- **pathwise.urls:** Root URL routing that includes app URLs (home, users, initialSurvey, roadmap).
- **pathwise.settings:** Project config; loads `.env`, sets DB (SQLite), templates dirs, installed apps.
- **home:** Landing page view and template.
- **users:** Registration flow (`CustomUserCreationForm`); login/logout via `django.contrib.auth` templates.
- **initialSurvey:** `SurveyForm` + `Survey` model; `/survey` view stores a Survey linked to the logged-in user.
- **roadmap:** `Roadmap` model tied to `Survey` and user; `/roadmap` view generates content with **OpenAI** if empty.
- **django.contrib.auth:** Authentication, sessions.
- **Django Templates:** HTML rendering for all views.
- **Django ORM (models):** Persistence for `User`, `Survey`, `Roadmap` to **SQLite**.


## 1.3 Data Model (Relational)

Below is the **relational model** for the current Django codebase (apps: `users`, `initialSurvey`, `roadmap`). 

### Cardinalities
- One **User** ↔ **Profile** (1–to–1, required).
- One **User** ↔ **Survey** (1–to–1, optional).
- One **User** ↔ **Roadmap** (1–to–1, required).
- One **Survey** ↔ **Roadmap** (1–to–1, optional).
- One **Survey** ↔ **Profile** (1–to–1, optional link stored in `users_profile.survey_id`).

### Implementation notes
- `Preferences` in **Survey** is stored as a **CSV string** by the MultiSelectField. If you prefer 3NF, split it into tables `availability_option` and a join table `survey_preference(survey_id, option_id)`.
- All **OneToOneField** relations are implemented as **UNIQUE foreign keys**.
- `created_at` on **Roadmap** is indexed for quick sorting/history.
## 2. Wireframe
https://www.figma.com/make/ablEHqmB7Mwjj61o9Y2oAJ/Dise%C3%B1ar-wireframe-landing-page?node-id=0-1&t=9J4sQwzc3C4npnNr-1
## 3. Video
https://youtu.be/wVAsVkkLZNo
