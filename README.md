This is an end-to-end Fallout-style interactive terminal — React frontend + Spring Boot backend, running serverless on AWS Lambda with a PostgreSQL database on Neon. Containerized with Docker and built through a Jenkins CI/CD pipeline. Backend tested with JUnit and Mockito (mocking the database layer); frontend tested with Vitest and React Testing Library.

**Backend (Java 17 / Spring Boot):** ApiController exposes GET /api/message. VaultDwellerController and FoodStorageController provide full CRUD (GET/POST/PUT/DELETE) for vault dwellers and food storage items, backed by JPA repositories against a serverless Neon PostgreSQL database. WebConfig handles CORS for the deployed frontend origin. Deployed to AWS Lambda behind an API Gateway HTTP API using aws-serverless-java-container, with SnapStart enabled to cut Spring Boot cold starts from ~8s to ~1s. Infrastructure is defined as code in backend/template.yaml (AWS SAM), with database credentials passed in as deploy-time parameters rather than stored in the repo. Also containerized with a multi-stage Dockerfile (Maven build stage → lightweight JRE runtime stage). A Jenkins pipeline (Jenkinsfile) automatically builds the JAR, runs the test suite against an in-memory H2 database, and builds the Docker image on every push to main.

**Frontend (Vercel — React + TS + Vite):** IntegratedTerminal.tsx plays terminal.mp4 as a background, overlays live text positioned on the CRT screen, fetches the backend message, and types it out via TypingText.tsx. A styled input lets users type commands to switch between screens or walk through multi-step flows to add or remove vault dwellers and food storage items, with input validation along the way.

**Flow:** page loads → video renders → fetch hits the API Gateway endpoint → Lambda runs the Spring Boot app → response gets typed onto the screen → user can type commands to navigate, view the dweller/food storage databases, or add/remove entries directly from the terminal.

**Architecture history:** originally ran on an EC2 instance (Caddy reverse proxy for HTTPS, Elastic IP) with PostgreSQL on RDS. Migrated to Lambda + Neon to cut hosting costs from ~$30/month to near $0 for a low-traffic app, without rewriting the Spring Boot/JPA code.

**Live deployment:** https://working-fallout-terminal.vercel.app/

**Run locally:** `cd backend && ./mvnw spring-boot:run` (port 8080), `cd frontend && npm run dev` (port 5173). Note frontend/src/config.ts points at the production API, so change it to http://localhost:8080 if you want the local frontend to talk to a local backend.

**Deploy the backend:** from backend/, run `./mvnw clean package -Plambda -DskipTests`, then `sam deploy --guided` (first time) or `sam deploy` (after that).

**Commands:** Help, Status, Back, Exit, Vault boy, Dwellers, Food Storage, Add Dweller, Add Food, Remove Dweller, Remove Food

<img width="1615" height="892" alt="falloutterminal" src="https://github.com/user-attachments/assets/d96642c0-37d2-4ea4-ba34-bcac92923b15" />
