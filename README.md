# Factorio-Blueprint-Generator

This tool generates a blueprint, from a specification of factories and flows.

## Goal
The intention is that the tool can integrate with solvers, so the solver provides the recipies to execute, the number of factories needed, the capacity between factory types.
This tool will then lay out the recipies to an acctual blueprint.



# Quick start

## Installation
Download the source code
```
git clone Factorio-Blueprint-Generator
```

### With docker
This installs both dev and non-dev requirements for now.
```
docker build -t fbg .
```
To enter interactive environment
```
docker run -it fbg
```

### Without docker
To install the server execute the following steps.

Windows:
```
cd server
python -m venv .fbg
.fbg\Scripts\activate.bat
pip install -r requirements.txt
```

Linux or MacOS:
```
cd server
python -m venv .fbg
source .fbg/bin/activate
pip install -r requirements.txt
```


## Run test
```
cd server
pip install -r requirements-dev.txt
python -m unittest
```


## Running server
To run the server:
```
cd server
python server.py
```

## Build documentation
The documentation is built with Sphinx
```
cd doc
make clean html
```

The server API is specified in OpenAPI file server/fbg-api.yaml
If the server runs at port 5000 on localhost, the API documentation
can be read at http://localhost:5000/ui


# Factorio Wiki

https://wiki.factorio.com


# Overall Project Architecture

## System Overview

The Factorio Blueprint Generator is a multi-layered system that transforms factory specifications into Factorio blueprint strings. The architecture follows a modular design with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend UI                              │
│              (Browser-based Interface)                      │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP/JSON
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              API Server Layer                               │
│           (Connexion + Flask + OpenAPI)                     │
│                                                             │
│  - GET  /                 (Health check)                   │
│  - POST /process          (Blueprint generation)           │
│  - POST /compute-flow     (Flow analysis)                  │
└─────────────┬──────────────────────────┬────────────────────┘
              │                          │
              ▼                          ▼
    ┌──────────────────┐      ┌──────────────────┐
    │  Blueprint       │      │  Flow Analysis   │
    │  Generation      │      │  Module          │
    │  Pipeline        │      │                  │
    └──────────────────┘      └──────────────────┘
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
    ┌─────────────────────────────────────────┐
    │  Core Processing Modules                │
    │                                         │
    │  - solver.py     (Layout & Routing)    │
    │  - layout.py     (Grid Management)     │
    │  - flow.py       (Flow Computation)    │
    │  - analyze.py    (Blueprint Analysis)  │
    └─────────────────────────────────────────┘
       │
       ▼
    ┌─────────────────────────────────────────┐
    │  External Dependencies                  │
    │                                         │
    │  - factoriocalc  (Game mechanics)      │
    │  - networkx      (Graph algorithms)    │
    └─────────────────────────────────────────┘
```

## Core Components

### 1. **Server Layer** (`server.py`)
- **Framework**: Connexion (OpenAPI framework built on Flask)
- **Port**: 5011
- **Features**:
  - CORS support for cross-origin requests
  - OpenAPI specification-driven routing
  - Comprehensive logging to `server.log`

**Endpoints**:
- `GET /` - Health check endpoint
- `POST /process` - Generates a blueprint from input specifications
- `POST /compute-flow` - Analyzes blueprint flow and returns input/output requirements

### 2. **API Specification** (`fbg-api.yaml`)
- OpenAPI 3.0.3 specification file
- Defines all API endpoints, request/response schemas, and documentation
- Automatically generates interactive API docs accessible at `http://localhost:5011/ui`

### 3. **Blueprint Generation Pipeline** (`solver.py`)
The main orchestrator for converting factory specifications into blueprints. Key workflow:

1. **Machine Specification**: Define desired output, input items, and throughput
2. **Factory Calculation**: Uses `factoriocalc` library to compute required machines and recipes
3. **Spatial Layout**: 
   - Places machines randomly on a construction site
   - Applies spring physics simulation for optimal spacing
   - Validates placement within grid boundaries
4. **Connection Management**: Routes belts and inserters between machines
5. **Pathfinding**: Uses A* algorithm for optimal routing
6. **Blueprint Conversion**: Converts the layout to Factorio blueprint string format

**Key Classes**:
- `FactoryNode`: Represents machines and their ports (inputs/outputs)
- Various layout functions for positioning and optimization

### 4. **Grid Management** (`layout.py`)
Manages the physical construction site where blueprints are placed.

**Key Classes**:
- `ConstructionSite`: 2D grid representation of the blueprint area
  - Tracks reserved cells to prevent overlaps
  - Converts layout to Factorio blueprint string format
  
**Features**:
- Sparse array implementation (only reserved cells are stored)
- Efficient for large blueprint dimensions
- Visual representation of grid state

### 5. **Flow Analysis** (`flow.py`)
Computes material flow through factory networks using graph theory.

**Key Classes**:
- `Node`: Represents a processing unit (machine, transport, etc.)
  - Tracks input/output flows
  - May contain recipes for item transformation
- `Graph`: Flow network representation

**Algorithm**:
- Uses NetworkX for graph operations
- Computes maximum flow scenarios
- Identifies bottlenecks and flow requirements

### 6. **Blueprint Analysis** (`analyze.py`)
Extracts and analyzes existing Factorio blueprints.

**Capabilities**:
- Extracts flow graphs from blueprint strings
- Categorizes entity types (supported vs ignored)
- Future: Flow bottleneck detection
- Future: Automatic production expansion

### 7. **Utility Modules**
- **`vector.py`**: 2D vector operations for positioning
- **`a_star_factorio.py`**: A* pathfinding implementation for routing
- **`force_layout_pandas.py`**: Force-directed graph layout algorithm
- **`node.py`**: Node abstraction for graph operations
- **`constants.py`**: Game constants and configuration

## Data Flow

### Blueprint Generation Workflow
```
Client Request (POST /process)
    ↓
Server receives JSON input
    ↓
GenerateBlueprint() function
    ├─ Load game configuration (via factoriocalc)
    ├─ Calculate required machines and recipes
    ├─ Create ConstructionSite (64×64 grid)
    ├─ Generate FactoryNodes from machines
    ├─ randomly_placed_machines() - initial placement
    ├─ add_connections() - route belts/inserters
    ├─ spring() - optimize spacing via physics
    ├─ machines_to_int() - convert to integer coords
    ├─ place_on_site() - validate placement
    └─ site_as_blueprint_string() - generate output
    ↓
Return blueprint string to client
```

### Flow Analysis Workflow
```
Client Request (POST /compute-flow)
    ↓
find_blueprint_flow() function
    ├─ Parse blueprint export string
    ├─ Extract entities and connections
    ├─ Build flow graph (nodes and edges)
    ├─ compute_max_flow() - analyze capacities
    └─ Return inputs/outputs
    ↓
Client receives flow requirements
```

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| API Framework | Connexion + Flask | REST API with OpenAPI spec |
| Game Logic | factoriocalc | Factorio game mechanics & recipes |
| Spatial Layout | Custom + Spring Physics | Blueprint grid management |
| Graph Processing | NetworkX | Flow computation & pathfinding |
| Pathfinding | A* Algorithm | Optimal routing between machines |
| Logging | Python logging | Debug and error tracking |
| Middleware | Starlette CORS | Cross-origin request handling |

## Configuration & Logging

- **Configuration**: Machine preferences and game settings are configured in `GenerateBlueprint()`
- **Logging**: All operations logged to `server.log` with DEBUG level
- **Error Handling**: Comprehensive try-catch blocks with informative error messages

## Testing

Test suite located in `server/test/`:
- `test/astar/` - Pathfinding tests
- `test/flow/` - Flow computation tests
- `test/layout/` - Grid layout tests
- `test/solver/` - Blueprint generation tests

Run tests with: `python -m unittest`

## External Dependencies

- **factoriocalc**: Library providing Factorio game mechanics, recipes, and machine definitions
- **networkx**: Graph analysis and flow computation algorithms
- **pandas**: Data manipulation (used in force layout algorithm)
