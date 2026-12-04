# Sales Action — Fabric Apps for Power BI Pro

## Objective

Build a Fabric app called `sales-action` that allows sales managers to move from data analysis to business action within a single application.

The application must be fully compatible with a Power BI Pro workspace, without requiring a dedicated Fabric capacity or Fabric trial.

## Technical requirements

- Use the latest compatible Rayfin SDK.
- Connect to existing Power BI semantic model called `Sales Action` in the workspace `Sales Action` using a supported connector and delegated authentication.
- Retrieve sales metrics from the semantic model rather than duplicating DAX calculations in the frontend.
- Use the built-in PostgreSQL app database to persist action plans.
- Do not use Rayfin Functions, File Storage, anonymous access, or other features unavailable in Power BI Pro workspaces.
- Follow official documentation for authentication, authorization, database access and deployment.
- Inspect the existing project configuration and SDK version before implementing changes.

## Functional requirements

### Sales Performance

- Display revenue, target, achievement percentage and gap to target.
- Provide a monthly period selector.
- Display a ranked list of salespeople and their target achievement.
- Allow the manager to select a salesperson.
- Provide a form to create an action plan containing a description and due date.
- Associate each action with the selected salesperson and reference month.

### Action Plans

- Display existing action plans.
- Allow filtering by salesperson, reference month and status.
- Support Pending, In Progress and Completed statuses.
- Allow authorized users to update action status.
- Persist changes in the PostgreSQL app database.

## Design system

- Light-first, minimal and contemporary enterprise interface.
- Background: #F6F7F5.
- Cards: #FFFFFF.
- Primary accent: #185B50.
- Text: #172D27.
- Use amber for below-target indicators and green for achieved targets.
- Use a clean sans-serif typeface, generous whitespace and subtle borders.
- Avoid excessive gradients, shadows, animations and decorative elements.
- All user-facing text must be written in Brazilian Portuguese.

## Acceptance criteria

1. Sales metrics match the connected Power BI semantic model.
2. Action plans remain available after refreshing and reopening the application.
3. Action statuses can be updated by authorized users.
4. Data access and write permissions are properly enforced.
5. The application is deployed and tested in a Power BI Pro workspace.
6. No dedicated Fabric capacity or Fabric trial is required by the demonstrated solution.
7. Provide a README with setup, configuration, deployment steps and known limitations.

Prioritize simplicity, maintainability and a reliable end-to-end demonstration. Do not add features outside the defined scope without approval.