# 
<img width="942" height="969" alt="Untitled Diagram drawio (2)" src="https://github.com/user-attachments/assets/89c1f7e6-173f-4259-ad0b-03af8ac95127" />


## 
<img width="2958" height="697" alt="Untitled Diagram drawio (1) (1)" src="https://github.com/user-attachments/assets/d3e452f5-804d-4304-8d01-ca359f8e8198" />

### 

<img width="1723" height="1052" alt="Untitled Diagram drawio (3)" src="https://github.com/user-attachments/assets/4b2d5090-4a3d-462a-8870-a8a2c75eb403" />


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
