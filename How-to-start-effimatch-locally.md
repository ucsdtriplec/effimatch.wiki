# How to start effimatch locally

Note: This page is intended for Effimatch internal developers only.  
If you have any question regarding this topic, please contact the maintainer of this repository.

## Step 1:

**Clone the source code from GitLab**

- frontend: https://gitlab.com/ucsd-triple-c/referral-frontend
- backend: https://gitlab.com/ucsd-triple-c/referral-backend

## Step 2:

**start frontend and/or backend**

### frontend:

- install [nodejs](https://nodejs.org/en/) and [yarn](https://yarnpkg.com/)
- `cd` into the frontend directory
- run the following command to install dependencies:
  ```bash
  $ yarn
  ```
- run the following command to start the frontend server:

  ```bash
  $ yarn start:local
  ```

- the frontend server will be started on localhost:3000

### backend:

- install MySQL locally
- `cd` into the backend directory
- create corresponding database and user as specified in `application-local.yml`
- let your IDE automatically install the dependencies, or run the following command to install dependencies:
  ```bash
  $ mvn clean install
  ```
- make the active profile configuration in `application.yml` as follows:

  ```yaml
  spring:
    profiles:
      active: local
  ```

- start the backend server in your IDE
- the backend server will be started on localhost:8080
