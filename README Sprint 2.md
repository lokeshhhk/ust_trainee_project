# Bed Management System and Capacity Planning

A Flask-based REST API for managing hospital beds, patient admission/discharge/transfer (ADT) events, bed requests and assignments, cleaning tasks, and ward capacity forecasts.

The application uses a modular Flask structure with service and schema layers, and persists application data in a relational database through SQLAlchemy.

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Application URLs](#application-urls)
- [API Reference](#api-reference)
  - [Health Checks](#1-health-checks)
  - [Bed Management](#2-bed-management)
  - [ADT Integration](#3-adt-integration)
  - [Bed Requests and Assignments](#4-bed-requests-and-assignments)
  - [Cleaning Management](#5-cleaning-management)
  - [Ward Forecasting](#6-ward-forecasting)
- [Project Structure](#project-structure)

## Features

### Bed Management
- Create, view, filter, update, and delete beds.
- Retrieve available beds.
- Update bed information separately from bed status.
- Validate bed status changes through the service layer.

### ADT Integration
- Receive ADT events from an external hospital information system.
- Configure ADT sources and their starting sequence numbers.
- Retrieve configured sources and event history.
- Filter events and resend requests by source.
- Monitor missing-sequence resend requests.

### Bed Requests and Assignments
- Create and retrieve patient bed requests.
- View requests in priority order.
- Find beds compatible with a request.
- Assign a bed to a specific request.
- Assign the next eligible priority request.
- Retrieve assignment history.

### Cleaning Management
- View all cleaning tasks.
- View pending and overdue cleaning tasks.
- Complete a cleaning task and retrieve the updated bed information.

### Ward Forecasting
- Forecast ward occupancy for 24 and 72 hours.
- Estimate the additional beds needed for a ward over a supported forecast period.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Flask | REST API framework |
| MySQL | Relational database |
| SQLAlchemy | ORM and database access |
| Flask-Migrate | Database schema migrations |
| Marshmallow | Request validation and serialization |
| pytest | Automated testing |
| Postman | API testing |
| Git and GitHub | Version control |

## Application URLs

Base URL for local development: `http://127.0.0.1:5000`.

The endpoints below are taken from the application's route definitions.

## API Reference

### 1. Health Checks

| Method | Endpoint | Description | Success |
|---|---|---|---|
| GET | `/api/health` | Checks whether the API is running. | `200 OK` |
| GET | `/api/health/db` | Checks database connectivity. | `200 OK` |

### 2. Bed Management
Base path: `/api/beds`
| Method | Endpoint | Description | Success |
|---|---|---|---|
| POST | `/api/beds` | Creates a bed. | `201 Created` |
| GET | `/api/beds` | Retrieves all beds. | `200 OK` |
| GET | `/api/beds/available` | Retrieves available beds. | `200 OK` |
| GET | `/api/beds/{bed_id}` | Retrieves a bed by ID. | `200 OK` |
| PATCH | `/api/beds/{bed_id}` | Updates bed information. | `200 OK` |
| PATCH | `/api/beds/{bed_id}/status` | Updates a bed's status. | `200 OK` |
| GET | `/api/beds/ward/{ward}` | Retrieves beds in a ward. | `200 OK` |
| GET | `/api/beds/status/{status}` | Retrieves beds by status. | `200 OK` |
| DELETE | `/api/beds/{bed_id}` | Deletes a bed. | `200 OK` |

### 3. ADT Integration
Base path: `/api/v1/adt`
| Method | Endpoint | Description | Success |
|---|---|---|---|
| POST | `/api/v1/adt/events` | Receives and processes an ADT event. | `200 OK` |
| POST | `/api/v1/adt/sources` | Configures an ADT source and starting sequence. | `201 Created` |
| GET | `/api/v1/adt/sources` | Retrieves configured ADT sources. | `200 OK` |
| GET | `/api/v1/adt/events` | Retrieves ADT event history. | `200 OK` |
| GET | `/api/v1/adt/resend-requests` | Retrieves resend requests. | `200 OK` |

### 4. Bed Requests and Assignments
Base path: `/api/v1/bed-requests`
| Method | Endpoint | Description | Success |
|---|---|---|---|
| POST | `/api/v1/bed-requests` | Creates a bed request. | `201 Created` |
| GET | `/api/v1/bed-requests` | Retrieves all bed requests. | `200 OK` |
| GET | `/api/v1/bed-requests/{request_id}` | Retrieves one bed request. | `200 OK` |
| GET | `/api/v1/bed-requests/priority-queue` | Retrieves requests in priority order. | `200 OK` |
| GET | `/api/v1/bed-requests/{request_id}/compatible-beds` | Retrieves beds compatible with a request. | `200 OK` |
| POST | `/api/v1/bed-requests/{request_id}/assign` | Assigns a bed to a specific request. | `200 OK` |
| POST | `/api/v1/bed-requests/assign-next` | Assigns the next eligible priority request. | `200 OK` |
| GET | `/api/v1/bed-requests/assignments` | Retrieves assignment history. | `200 OK` |

### 5. Cleaning Management
Base path: `/api/v1/cleaning`
| Method | Endpoint | Description | Success |
|---|---|---|---|
| GET | `/api/v1/cleaning/tasks` | Retrieves all cleaning tasks. | `200 OK` |
| GET | `/api/v1/cleaning/tasks/pending` | Retrieves pending cleaning tasks. | `200 OK` |
| GET | `/api/v1/cleaning/tasks/overdue` | Retrieves overdue cleaning tasks. | `200 OK` |
| PATCH | `/api/v1/cleaning/tasks/{task_id}/complete` | Completes a cleaning task. | `200 OK` |

### 6. Ward Forecasting
Base path: `/api/v1/forecast`
| Method | Endpoint | Description | Success |
|---|---|---|---|
| GET | `/api/v1/forecast/{ward}/24-hours` | Forecasts occupied beds for the next 24 hours. | `200 OK` |
| GET | `/api/v1/forecast/{ward}/72-hours` | Forecasts occupied beds for the next 72 hours. | `200 OK` |
| GET | `/api/v1/forecast/{ward}/additional-beds` | Estimates additional beds needed for a ward. | `200 OK` |

## Project Structure

The application is organized into separate areas for routes, services, schemas, models, and database extensions. The exact filenames may vary as the project evolves.
