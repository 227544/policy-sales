# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a blockchain-based insurance policy sales platform built on **Hyperledger Fabric**. It consists of two Java modules:

- **`insurance-chaincode/`** — Fabric smart contract (chaincode) built with Gradle, deployed on-chain
- **`insurance-sales-api/`** — Spring Boot 2.7 REST API that connects to the Fabric network via the Gateway Java SDK

Supporting infrastructure:
- **`scripts/`** — Shell scripts for standing up/tearing down the full stack
- **`explorer/`** — Hyperledger Explorer for browsing blockchain activity

## Build Commands

### Chaincode (Gradle)
```bash
cd insurance-chaincode
./gradlew build          # compile and test
./gradlew installDist    # build distributable JAR into build/install/insurance-chaincode
./gradlew test           # run unit tests
```

### API (Maven)
```bash
cd insurance-sales-api
mvn clean install        # compile, test, and package
mvn clean package        # build the fat JAR only (skips install to local repo)
mvn test                 # run tests
```

### Full stack
```bash
# Start everything (downloads Fabric binaries, creates channel, deploys chaincode, starts API on :8080)
./scripts/setupNetwork.sh up

# Tear down all containers and artifacts
./scripts/setupNetwork.sh down

# Start Hyperledger Explorer on :8081 (credentials: exploreradmin / exploreradminpw)
./scripts/setupExplorer.sh up
./scripts/setupExplorer.sh down
```

The `setupNetwork.sh up` command: builds the chaincode → downloads `fabric-samples` → starts a CouchDB-backed test network → deploys the chaincode to `mychannel` → copies TLS/MSP certificates into the API resources → runs `mvn clean package` → builds a Docker image → starts the API container on the `fabric_test` Docker network.

## Architecture

### Data flow
```
HTTP client → PolicyController → PolicyService → Fabric Gateway SDK → mychannel → InsuranceChaincode (PolicyContract)
```

`PolicyService` holds a long-lived `Gateway` instance initialized at startup (`@PostConstruct`). Each request obtains a `Network` and `Contract` from that gateway and calls `submitTransaction` (for writes) or `evaluateTransaction` (for reads).

### Chaincode structure
`InsuranceChaincode` is the entry point (`@Default`) and extends `PolicyContract`, which contains all transaction logic. `EligibilityContract` is a plain class (not a Fabric contract) instantiated directly by `PolicyContract` to encapsulate validation rules.

**Policy lifecycle states:** `ACTIVE` → `CANCELLED` or `CLOSED`. Only `ACTIVE` policies can be cancelled; `CLOSED` or `CANCELLED` policies cannot be updated.

**Policy ID:** The Fabric transaction ID (`stub.getTxId()`) is used as the policy ID — there is no separate ID generation step.

**Date representation:** All dates are stored and transmitted as **millisecond epoch timestamps as strings** (e.g., `"1735689600000"`), not ISO date strings. The API and chaincode both parse these with `Long.parseLong(dateStr)`.

**Refund rule:** Cancellation more than 7 days before the travel start date returns 80% of the premium; otherwise 0%.

### JSON serialization inconsistency
The chaincode uses **Gson** (`Policy.toJson()` / `Policy.fromJson()`). The API uses **Jackson** (`ObjectMapper`). When the API sends a `CreatePolicyDTO` to the chaincode it serializes with Jackson; the chaincode deserializes with Gson. Keep field names consistent — both use camelCase property names matching `@SerializedName` / `@JsonProperty` annotations.

### Identity / wallet
`WalletService` reads `admin-cert.pem` and `admin-key.pem` from the `credentials.path` directory at startup and adds them to a filesystem wallet. The `setupNetwork.sh` script copies these files from the Fabric test-network's `organizations/` directory into `insurance-sales-api/src/main/resources/credentials/` before building the Docker image.

### Configuration
`application.properties` paths (`wallet.path`, `connection.profile.path`, `credentials.path`) resolve to `/etc/hyperledger/…` inside the container. These are populated by the `Dockerfile` `COPY` instructions from the resources directory.

## API Endpoints

All endpoints are under `/api/policies` and documented in Swagger UI at `http://localhost:8080/swagger-ui.html`.

| Method | Path | Chaincode function |
|--------|------|--------------------|
| POST | `/create` | `createPolicy` |
| GET | `/{policyId}` | `queryPolicy` |
| GET | `/findAll` | `queryAllPolicies` |
| GET | `/holder/{documentId}` | `queryByHolderdocumentId` |
| PUT | `/{policyId}/status?newStatus=…` | `updatePolicyStatus` |
| POST | `/cancel/{policyId}` | `cancelPolicy` |

## Key Constraints

- Java 11 is required for both modules.
- The API **cannot run outside Docker** without a live Fabric network — `PolicyService.init()` will fail if it cannot connect to the gateway.
- `queryByHolderdocumentId` uses a CouchDB rich query (`getQueryResult` with a JSON selector on `documentId`). This only works when the network is configured with CouchDB state DB, as `setupNetwork.sh` does via `-s couchdb`.
- The chaincode test class (`PolicyContractTest`) is a stub with no tests implemented yet.
