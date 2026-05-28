# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Blockchain-based insurance policy sales system built on Hyperledger Fabric. Two independent Java modules communicate at runtime: `insurance-chaincode` runs inside Fabric peers and `insurance-sales-api` connects to the Fabric network via the Gateway SDK.

## Commands

### Chaincode (Gradle, Java 11) — from `insurance-chaincode/`
```bash
./gradlew build          # Compile and run tests
./gradlew test           # Run tests only
./gradlew installDist    # Package JAR to build/install/insurance-chaincode/
```

### API (Maven, Java 11) — from `insurance-sales-api/`
```bash
mvn clean install        # Compile and package
mvn test                 # Run tests only
mvn spring-boot:run      # Run locally (requires Fabric network up)
docker build -t insurance-sales-api .   # Build Docker image
```

### Network lifecycle — from repo root
```bash
./scripts/setupNetwork.sh up    # Start Fabric network + deploy chaincode + start API container
./scripts/setupNetwork.sh down  # Tear down network
./scripts/setupExplorer.sh up   # Start Hyperledger Explorer (localhost:8081)
./scripts/setupExplorer.sh down
```

## Architecture

### Data flow
```
REST Client → insurance-sales-api (Spring Boot :8080)
                    ↓ fabric-gateway-java SDK
             Hyperledger Fabric ("mychannel")
                    ↓
             insurance-chaincode (PolicyContract)
                    ↓ world state ledger
             Policy records (JSON)
```

### Chaincode module (`insurance-chaincode/`)
- `InsuranceChaincode` extends `PolicyContract` and is the Fabric entry point (`ContractRouter.main`).
- `PolicyContract` handles all ledger transactions. It delegates business-rule validation to `EligibilityContract` (plain Java class, not a `@Contract`).
- Models (`Policy`, `TravelInfo`, `Passenger`, `InsuranceProduct`, `Refund`) use Gson for JSON serialization to/from ledger state.
- Policy lifecycle: `ACTIVE` → `CLOSED` or `CANCELLED`. Only `ACTIVE` policies can be cancelled or updated.
- Dates are stored and received as Unix millisecond timestamps (strings).
- Refund logic in `cancelPolicy`: 80% of premium if cancelled >7 days before travel start, otherwise 0%.
- The `policyId` is the Fabric transaction ID (`stub.getTxId()`), set at creation.

### API module (`insurance-sales-api/`)
- Spring Boot 2.7 REST API, all routes under `/api/policies`.
- `PolicyService` initialises a Fabric `Gateway` at startup (`@PostConstruct`) using a filesystem wallet and connection profile injected via `application.properties`.
- Wallet/connection config is injected from environment at runtime (paths under `/etc/hyperledger/`); local development requires those files to be present or the service to be run via the Docker compose setup.
- `submit` vs `evaluate`: write operations (`createPolicy`, `updatePolicyStatus`, `cancelPolicy`) call `contract.submitTransaction`; read operations use `contract.evaluateTransaction`.
- Swagger UI available at `http://localhost:8080/swagger-ui.html`.
- Channel name is hardcoded as `"mychannel"`, contract name as `"insurance-chaincode"`.

### Key configuration
- `insurance-sales-api/src/main/resources/connection-org1.json` — Fabric network connection profile (bundled in the image).
- `explorer/connection-profile/test-network.json` — connection profile for Hyperledger Explorer.
- `application.properties` sets wallet/connection paths to `/etc/hyperledger/…` (Docker paths); override these for local runs.
