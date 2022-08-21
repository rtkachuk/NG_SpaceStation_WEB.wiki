At this page microservices API will be provided and described in details.
For now, application contain 3 main microservices:
- SS_Position: main service, that contain all data about player's movement.
- SS_MapLoader: service, that covers map loading, and hold all information about walls and main information about "static" objects (space, floor, etc.)
- SS_Connector: service, that send messages to all players, and can be accessible via REST API.