# PropertyHub

PropertyHub is a real estate platform designed to simplify property discovery, management and enquiries. It enables users to explore property listings, search using flexible filters, and connect with property owners through property enquiries.

The project is being developed with a focus on usability, maintainability and scalable application architecture.

## Project Structure

```text
propertyhub/
├── README.md
├── docs/
│   ├── user-stories.md
│   ├── api.md
│   ├── database.md
│   ├── schema.dbml
│   ├── test-plan.md
│   └── wireframes/
├── backend/
└── frontend/
```

## Documentation

Detailed project requirements, design decisions and technical specifications are maintained in the `docs/` directory.

| Document                                   | Description                                                            |
| ------------------------------------------ | ---------------------------------------------------------------------- |
| [User Stories](docs/user-stories.md)       | MVP user stories, out-of-scope features and future improvements.       |
| [API Documentation](docs/api.md)           | API endpoints, request and response contracts, and access permissions. |
| [Database Documentation](docs/database.md) | Database schema, relationships, deletion rules and design decisions.   |
| [Database Schema](docs/schema.dbml)        | DBML source for the entity relationship diagram.                       |
| [Test Plan](docs/test-plan.md)             | Testing scenarios, expected outcomes and acceptance criteria.          |
| [Wireframes](docs/wireframes/)             | Application wireframes and outstanding design decisions.               |

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

Clone the repository:

```bash
git clone <repository-url>
cd propertyhub
```

Install the backend dependencies:

```bash
cd backend
npm install
```

Install the frontend dependencies:

```bash
cd ../frontend
npm install
```

### Running the Application

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in a separate terminal:

```bash
cd frontend
npm run dev
```

_Note: The commands above assume the respective projects use npm and provide a `dev` script in their `package.json` files._

## Project Status

PropertyHub is under development. Features, documentation and implementation will evolve as the project progresses.

## Contributing

Contributions, suggestions and feedback are welcome. Please refer to the project documentation before making changes to requirements, API contracts or database design.
