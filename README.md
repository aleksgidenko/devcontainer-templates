# Development Container Templates

https://containers.dev/

## Setup

Copy a specific .devcontainer/ folder to the root directory of your project.

### VS Code

Getting Started (Quick Steps)
 - Install prerequisites (VS Code, Docker, Dev Containers extension).
 - Open your project folder in VS Code.
 - Reopen in container:
   A prompt will appear, or you can run the command Dev Containers: Reopen in Container from the Command Palette.
   VS Code will build the container (this may take a few minutes the first time) and connect to it. 

### Dev Container CLI

Install the Dev Container CLI:
```
npm install -g @devcontainers/cli
```

Then run:
```
devcontainer up --workspace-folder .
```

This will:
- build the container
- mount your project
- start it

Then you can attach however you want:
```
docker exec -it <container> bash
```
