# Fortuner AutoAssist - Interactive Demo

A front-end demo of the Toyota Fortuner AutoAssist vehicle troubleshooting assistant.
It uses simulated data only (no backend, no database, no API keys).

## Run
Open `index.html` in any browser. No installation needed.

## Demo logins
| Role | Username | Password | OTP |
|---|---|---|---|
| Technician | ravi.tech | any | 482915 |
| Maintenance Engineer | anita.eng | any | 482915 |
| Administrator | suresh.admin | any | 482915 |

## Files
- `index.html` - page shell
- `style.css` - styling
- `app.js` - screens, roles, sample data and workflow logic

## Modules
- Auth: login, register, forgot password, OTP verification (2-minute timer)
- Technician: Dashboard, Vehicles, AutoAssist Chat, Fault Codes, My Work Orders
- Maintenance Engineer: Work Order Review, High-Risk Approval, Diagnosis and Closure
- Administrator: Documents, Fault Codes, Users, Safety Rules, Settings

## Host free
Upload this folder to GitHub and enable GitHub Pages, or drag it into Netlify.
