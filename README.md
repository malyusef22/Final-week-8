# TrainFlow - Training Management Frontend

Maram Saleh Alyusef

Angular frontend for COOP Training Management System. It consumes the existing Spring Boot REST API and covers authentication, role-based access, assignment CRUD, submission workflow, trainees, courses, dashboard reports, validation, filtering, sorting and pagination.

## Stack

- Angular 20 with standalone components and routing
- Bootstrap 5.3 installed with npm
- Reactive Forms and typed HttpClient services
- Spring Boot 3 / MySQL backend running with Podman

## Start the backend

From the repository root:

```cmd
podman compose up -d --build
podman ps
podman logs training-app
```

Backend API: `http://localhost:8085/api`

The Spring Boot and MySQL containers run on the same `training-net` Podman network. CORS permits the Angular development origin `http://localhost:4200`.
https://github.com/malyusef22/training-management-system
## Start the frontend

```cmd
cd frontend
npm install
npm start
```

Open `http://localhost:4200`. The base API URL is stored in `src/environments/environment.ts` and `environment.prod.ts`.

Production check:

```cmd
npm run build
```

## Demo users

| Username | Password | Role | Access |
| --- | --- | --- | --- |
| `trainer` | `Trainer123!` | TRAINER | Dashboard, assignment create/update, trainee list, evaluation and rejection |
| `trainee` | `Trainee123!` | TRAINEE | Personal dashboard, assignment list/detail and own submissions |
| `admin` | `Admin123!` | ADMIN | Trainer access plus delete |

## Routes and guards

| Route | Component | Guard |
| --- | --- | --- |
| `/login` | LoginComponent | Public |
| `/dashboard` | DashboardComponent | authGuard |
| `/assignments` | AssignmentListComponent | authGuard |
| `/assignments/search/:keyword` | AssignmentListComponent | authGuard |
| `/assignments/filter/:value` | AssignmentListComponent | authGuard |
| `/assignments/detail/:id` | AssignmentDetailComponent | authGuard |
| `/assignments/add` | AssignmentFormComponent | trainerGuard |
| `/assignments/edit/:id` | AssignmentFormComponent | trainerGuard |
| `/assignments/:id/workflow` | SubmissionWorkflowComponent | authGuard |
| `/courses` | CourseListComponent | authGuard |
| `/trainees` | TraineeListComponent | trainerGuard |
| `/access-denied` | AccessDeniedComponent | Public |
| `/**` | PageNotFoundComponent | Public |

## Modules and workflow

- Assignments: complete CRUD, details, paged list, keyword search, course filter, page size and title/due-date sorting.
- Courses: list/view supporting module.
- Trainees: list/view and active-state management supporting module.
- Submission workflow: `SUBMITTED` or `LATE` at submission, then `EVALUATED` with score/feedback or `REJECTED` with a reason. Invalid transitions remain protected by Spring Boot.
- Dashboard endpoints: `/api/summary/training`, `/api/summary/progress` and the trainee-specific `/api/summary/my-training`.

The custom `statusLabel` pipe formats workflow status. The custom `appOverdue` directive highlights overdue assignments. Built-in `date` and `number` pipes are used with parameters.

## Error handling

The interceptor adds the Basic authorization header. HTTP 401 redirects to login and HTTP 403 redirects to access denied. Components show backend 404 and 409 messages. Backend field validation errors are displayed under matching form fields, and submit buttons are disabled while forms are invalid or submitting.

## Assumptions and limitations

- The demo TRAINEE account is associated with the first active trainee seeded by the backend because the original backend user table has no trainee foreign key.
- Bootstrap JavaScript widgets are not required; navigation and screens work with Angular and Bootstrap CSS.
- The production API URL is currently localhost and should be changed in `environment.prod.ts` for another server.
