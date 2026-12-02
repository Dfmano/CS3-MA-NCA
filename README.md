# Innovatech account manager

HR web app: create, disable and delete employees. Each action is carried out in
PostgreSQL, Active Directory (Dualzit.nl) and AWS IAM, and written to an audit log.

## Setup
1. Export the domain's root CA certificate as Base-64 (PEM) to `certs/ca.pem`.
2. Active Directory
   - Create the service account (e.g. `svc-accountapp`). In ADUC, right-click `OU=DUALZIT`,
     choose Delegate Control: create/delete user objects, reset passwords, modify group membership.
   - Create the security group `APP-HR-Users` and add the HR staff who may use the app.
3. AWS
   - IAM groups Administration, ICT, Management, Sales get `aws/employee-s3-policy.json`
     (replace `BUCKET_NAME`).
   - Create an IAM user for the app with `aws/app-user-policy.json` and put its access keys in `.env`.
4. `docker compose up --build`, then open http://localhost:8000

## Notes
- Provisioning runs in the background and is repeatable: if AD or AWS fails, the row shows the error
  and the Retry button runs only what is missing.
- The app only changes AD/IAM users it created itself (AD description / IAM tag), so it cannot
  overwrite or delete other accounts that share a username.
- Delete removes the IAM user, its keys and group memberships first; the employee's S3 folder is kept.
- The site runs on plain HTTP. For anything beyond a demo, put a TLS reverse proxy in front.

## Roles
- **HR** (members of `APP-HR-Users`): full access to employees and the audit log.
- **Self-service users** (active accounts created through the app whose department is listed in
  `SELF_SERVICE_GROUPS`, default `Sales`; use e.g. `Sales,ICT` for more): can sign in and see only
  "My account": change their own phone number and password. Name and department stay with HR.
  Every employee query uses the signed-in username, so other accounts cannot be viewed or changed.
- A new employee must change the temporary password once on a Windows domain PC before the app accepts it.
- Self-service needs the service account to have "Read and write general information" and
  "Read and write account restrictions" on the department OUs (add them in Delegate Control).

## Kubernetes (minikube) and CloudWatch
1. `minikube start --driver=docker --cni=calico --cpus=2 --memory=4096` (Calico enforces the NetworkPolicies).
2. In the project folder: `minikube image build -t hrm-app:1.0 .`
3. `kubectl apply -f k8s/00-namespaces.yaml`
4. Secrets (never commit these files):
   - `kubectl -n hrm create secret generic hrm-env --from-env-file=.env`
   - `kubectl -n hrm create configmap ad-ca --from-file=ca.pem=certs/ca.pem`
   - `aws-logs.env` holds `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (and `AWS_SESSION_TOKEN` only for temporary keys) of the IAM user `svc-hrm-logs`, which gets `aws/logs-policy.json`.
     `kubectl -n logging create secret generic aws-logs --from-env-file=aws-logs.env`
   - Keycloak only: `kubectl -n hrm create secret generic keycloak-admin --from-literal=KC_BOOTSTRAP_ADMIN_USERNAME=admin --from-literal=KC_BOOTSTRAP_ADMIN_PASSWORD=<choose one>`
5. `kubectl apply -f k8s/`
6. Open the app: `minikube service hrm-app -n hrm --url`
7. Logs: `kubectl -n logging logs ds/fluent-bit`, then CloudWatch → Log groups → `/innovatech/hrm-app`.
