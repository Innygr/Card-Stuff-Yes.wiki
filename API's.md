Method 	Path 	Purpose
GET 	/api/health 	Health response
GET 	/api/status 	Status response
GET 	/api/cards 	Shared card catalogue
GET 	/api/multiplayer/me 	Current guest identity
GET 	/api/multiplayer/current 	Current unfinished match
POST 	/api/multiplayer/name 	Set guest display name
GET 	/api/multiplayer/matches 	List waiting matches
POST 	/api/multiplayer/matches 	Create a match
GET 	/api/multiplayer/matches/:id 	Read a match for a participant
POST 	/api/multiplayer/matches/:id/join 	Join a waiting match
POST 	/api/multiplayer/matches/:id/leave 	Leave/cancel a match
POST 	/api/multiplayer/matches/:id/action 	Play a turn action