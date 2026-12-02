# WorkSphere

WorkSphere is a front-end portfolio demo of a company workforce portal: attendance, tasks, performance reviews,
equipment and payroll views for five roles. It is built with plain HTML, CSS and JavaScript and runs fully in the
browser. All people, numbers and the company itself are made up; nothing is sent anywhere.

**Live demo:** https://sabahatatta200.github.io/WorkSphere/

## Features
- Role-based sign-in and navigation (Employee, Manager, Task Assigner, HR Admin, CEO)
- Attendance check-in / check-out with monthly history and late status
- Task board with create & assign, priorities, due dates and status updates
- Monthly performance evaluations with score breakdown
- Equipment register (laptops, monitors, headsets, access cards)
- Payroll history with a demo text payslip download
- Employee directory, executive overview and HR admin page
- Calendar, messages, announcements, profile photo upload, settings, export and reset
- Responsive layout for desktop, tablet and phone; all changes saved in `localStorage`

## Demo logins (made-up accounts, `.test` domain)
| Role | Email | Password |
| --- | --- | --- |
| Employee | `amna@worksphere.test` | `Amna123` |
| Manager | `manager@worksphere.test` | `Manager123` |
| Task Assigner | `tasks@worksphere.test` | `Tasks123` |
| HR Admin | `hr@worksphere.test` | `HR123` |
| CEO | `ceo@worksphere.test` | `CEO123` |
| Employee (Marketing) | `hira@worksphere.test` | `Hira123` |
| Employee | `sara@worksphere.test` | `Sara123` |
| Employee | `kamran@worksphere.test` | `Kamran123` |

Do not enter a real password: this is a demo and everything stays in your browser.

## Run locally
Open `index.html` in a modern browser, or serve the folder with any static server
(for example `npx serve .` or `python -m http.server`). No backend or build step is needed.

## Built by
Built by Sabahat Atta. Portfolio: https://sabahatatta200.github.io/Portfolio/
