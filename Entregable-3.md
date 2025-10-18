

# 1. Architecture and data 

<img width="1495" height="1270" alt="deployment drawio" src="https://github.com/user-attachments/assets/380155e0-1bee-46cb-9f2a-26e7d8546eb3" />



## 
<img width="3385" height="1745" alt="component drawio" src="https://github.com/user-attachments/assets/d2ce0d09-ef8b-460b-a47c-5faa26471aa4" />


### 

<img width="1338" height="1744" alt="ERD drawio" src="https://github.com/user-attachments/assets/39517ea2-8737-4016-a074-74ef4addcd60" />

# Summary of changes
The Deployment Diagram was updated to represent a production-ready architecture instead of a local development setup. The new version separates the system into a Reverse Proxy (Nginx) for HTTPS and load management, a dedicated Django Application Server, a PostgreSQL database for production (with SQLite noted as a development fallback), an external object storage service for static and media files, and the OpenAI API as an external dependency. A .env / Secrets boundary was also added to illustrate secure management of API keys and credentials.

The Component Diagram was revised to explicitly show the interdependencies between Django applications and the underlying framework. It now depicts each app (home, users, initialSurvey, roadmap) with its internal modules (models, views, forms, templates), and includes arrows indicating how roadmap depends on initialSurvey, and initialSurvey depends on users. The diagram also clarifies how all apps interface with Django’s core services (ORM, Templates, and Auth) and external APIs, making maintenance easier.

Finally, the Data Model (ERD) was refined to align with the actual database schema implemented in the current codebase. The relationships were corrected to show proper one-to-one and optional connections between User, Profile, Survey, and Roadmap. Nullable foreign keys and on_delete behaviors were specified and timestamp fields (created_at, updated_at) were added to improve traceability. The ERD now reflects a normalized and consistent Django model structure.

# 2. Corporate image 
 ## Logo  
<img width="921" height="614" alt="image" src="https://github.com/user-attachments/assets/15cd5bf2-c144-4c02-9bff-c554c2c558ca" />

> Este logo todavía no ha sido implementado en la interfaz.

---

## slogan  
**“Construye tu futuro, paso a paso.”**  
Refleja el propósito de **Pathwise**: acompañar al usuario en su desarrollo profesional mediante una guía personalizada impulsada por inteligencia artificial.

---

## Paleta de colores  

| **Color**     | **Uso**                 | **HEX**   |
|----------------|-------------------------|------------|
| Azul cielo     | Fondo de secciones      | `#6DD5FA` |
| Azul medio     | Botones y resaltes      | `#2980B9` |
| Azul oscuro    | Navbar y footer         | `#0B132B` |
| Blanco         | Fondo de contenido      | `#FFFFFF` |
| Gris claro     | Bordes y tarjetas       | `#E0E0E0` |
| Negro          | Texto principal         | `#1A1A1A` |

---

## Capturas de las interfaces  

### Landing Page  
<img width="768" height="351" alt="image" src="https://github.com/user-attachments/assets/a6b1333c-a669-4fb3-be85-2223b669f6af" />
<img width="768" height="351" alt="image" src="https://github.com/user-attachments/assets/816905ba-f3dd-4adf-9974-dab175213254" />



---

###  Iniciar sesión y crear cuenta  
<img width="674" height="524" alt="image" src="https://github.com/user-attachments/assets/a155a739-2c77-4126-ad5e-9ebedf66d586" />
<img width="682" height="591" alt="image" src="https://github.com/user-attachments/assets/062e4131-00cf-4f69-8336-4e72d75790cb" />

 

---

###  Roadmap  
<img width="921" height="889" alt="image" src="https://github.com/user-attachments/assets/cc41d370-04b0-4089-990a-c6b814d7dfbf" />

# Video

https://youtu.be/gB-MYlpYggs


