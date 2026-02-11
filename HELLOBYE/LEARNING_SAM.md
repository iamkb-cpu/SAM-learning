# Learning AWS Serverless Application Model (SAM)

This document summarizes the steps we took to set up, troubleshoot, and run a Serverless Application using AWS SAM.

## 1. What is AWS SAM?
AWS SAM (Serverless Application Model) is an open-source framework for building serverless applications. It consists of:
*   **The SAM Template Specification**: An extension of AWS CloudFormation to define serverless resources (Functions, APIs, Tables) easily.
*   **The SAM CLI**: A command-line tool to build, test, and deploy these applications.

## 2. Environment Setup
Before starting, we ensured the necessary tools were installed on the Windows machine.

### Prerequisites Verified:
*   **Docker**: Required for running Lambda functions locally.
*   **Python/Node.js**: Runtimes for our code.

### Tools We Installed:
We found that the AWS CLI and SAM CLI were missing. We used `winget` to install them:
```powershell
# Install AWS Command Line Interface
winget install -e --id Amazon.AWSCLI

# Install AWS SAM Command Line Interface
winget install -e --id Amazon.SAMCLI
```
*Note: A terminal restart was required after installation for the commands to be recognized.*

## 3. The Project: HELLOBYE
We worked with a TypeScript-based SAM project named `HELLOBYE`.

### Key Files:
*   **`template.yaml`**: The blueprint of the application. It defines the AWS resources.
    *   Defined two Lambda functions: `HelloWorldFunction` and `ByeFunction`.
    *   Defined API Gateway events (`/hello` and `/bye`).
    *   Configured `Metadata` to use `esbuild` for bundling TypeScript.
*   **`hello-world/app.ts`**: The actual application logic containing `lambdaHandler` and `byeHandler`.

## 4. Troubleshooting: The `esbuild` Error
When identifying resources, `template.yaml` specified `BuildMethod: esbuild`. However, running `sam build` failed with:
> *Error: Esbuild Failed: Cannot find esbuild. esbuild must be installed on the host machine...*

### The Fix:
We installed `esbuild` globally explicitly to ensure the SAM CLI could locate it:
```powershell
npm install -g esbuild
```

## 5. Building and Running Locally
Once the environment was fixed, we followed the standard development workflow:

### Step 1: Build
Prepares the application artifacts (compiling TypeScript to JavaScript).
```powershell
sam build
```
*Success! Artifacts were created in the `.aws-sam/build` directory.*

### Step 2: Run API Locally
Simulates API Gateway locally to test our functions.
```powershell
sam local start-api
```
This started a local server on port 3000.

### Step 3: Test
We could then access our API endpoints in a browser:
*   `http://127.0.0.1:3000/hello`
*   `http://127.0.0.1:3000/bye`

## Useful SAM Commands Cheat Sheet
*   `sam init`: Initialize a new project.
*   `sam build`: Compile and prepare the app.
*   `sam local start-api`: Run a local API server.
*   `sam local invoke "FunctionName"`: Run a specific function once.
*   `sam deploy --guided`: Deploy the app to the AWS Cloud.
