# Event database description

Teamspeak Event | EventId | Invoker | Target | obj1 | obj2
----------------|---------|---------|--------|------|-----
OnClientJoin    | 1       |clientUID| null   |clientId| channelId
onClientLeave   | 2       |clientUID| null   |clientID| null
onClientMoved   | 3       |moverUID | clientUID| targetChannelId
