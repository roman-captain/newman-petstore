# Newman Petstore API Tests

API tests for Petstore using Newman (Postman collection runner).

## Tech Stack

- Newman 6.2.2
- newman-reporter-htmlextra
- GitHub Actions CI/CD

## Project Structure

- `.github/workflows/newman.yml` - CI pipeline
- `collections/` - Postman collection
- `environments/petstore.env.example.json` - environment template
- `reports/` - HTML reports (local only, gitignored)
- `package.json` - scripts and dependencies

## Test Coverage

| Request | Method | Assertion |
|---|---|---|
| Pet_Create | POST | Status 200 |
| Pet_Id_check_create | GET | Response time < 400ms |
| Pet_Update | PUT | Content-Type present |
| Pet_Id_check_update | GET | Body matches updated name |
| Pet_Delete | DELETE | Status name has OK |
| Pet_Id_check_delete | GET | Status 404 |

## How to Run

```bash
npm install
npm test
```

Run with HTML report:

```bash
npm run test:report
```

## CI/CD

Tests run automatically on every push to main branch via GitHub Actions.

Secrets `BASE_URL` and `API_KEY` are passed via GitHub Secrets.

HTML report is saved as an artifact and available for download from the Actions tab.
