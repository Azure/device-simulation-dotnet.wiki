This service allows to manage a pool of simulated devices, to test the end-to-end flow of device-to-cloud (D2C) telemetry, invoking cloud-to-device (C2D) commands, methods, etc.

The microservice provides a RESTful endpoint to create a simulation (only one), to start and stop the simulation. Each simulation is composed by a set of virtual devices, of different types, sending telemetry and receiving commands.

Repositories:
  [.NET](https://github.com/Azure/device-simulation-dotnet),
  [Java](https://github.com/Azure/device-simulation-java)

TCP port assigned to this web service: 9003

### Features:
1. Get list of device types that can be simulated
2. Create simulation passing in a list of device types (with a number each) to simulate; limit to max 100 devices
3. Create default simulation
4. Only one simulation can be created
5. Simulations start immediately, unless specified differently
6. Get details of the running simulation, incl. device types being simulated
7. Stop existing simulation
8. Start existing simulation
9. Optional: inject event in D2C telemetry, e.g. "spike to temperature"

Optionals: Prometheus endpoint, Swagger UI.

### Components
1. Web service: API for the UI to retrieve information and start/stop
2. Storage: simulation details, and status of the simulation On/Off
3. Simulation actors: background processes sending events

### Dependencies
1. IoT Hub Manager: tags, devices
2. Storage