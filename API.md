## Initialize WebSocket
```js
var webSocket = new WebSocket('ws://' + 'Server IP Address' + ':8000');
```

## WebSocket connection established
```js
webSocket.onopen = function(event) {
  // Indicate connection established on app
  appStauts.innerText = '';
};
```
## WebSocket disconnected
```js
webSocket.onclose = function(event) {
  // Select all switches 
  var checkboxes = document.querySelectorAll('input[type="checkbox"]');

  // Disable all switches
  checkboxes.forEach(function(checkbox) {
    checkbox.disabled = 'disabled';
  });

  // Indicate WebSocket is reconnecting
  appStauts.innerText = 'Connecting...';

  // Keep on reconnecting until connection is establishd
  setTimeout(initWebSocket, 5000);
};
```

### Events
```js
webSocket.onmessage = function(event) {
  // Parse string to JSON
  var message = JSON.parse(event.data);

  switch (message.event) {
    case 'init':
      // Show switch panel on app
      junkiri.init(message.data);
      break;

    case 'updateSwitch':
      // Update switch state
      junkiri.updateSwitch(message.data);
      break;

    case 'nodeConnected':
      // Enable all switches of particular Junkiri node
      junkiri.nodeConnected(message.data);
      break;

    case 'nodeDisconnected':
      // Disable all switches of particular Junkiri node
      junkiri.nodeDisconnected(message.data);
      break;
  }
};
```

## Event message

### init
Format
```
{
  "floor-1": {
    "name": "Floor name",
    "area": {
      "area-1": {
        "name": "Area name",
        "switch": [
          {
            "pin":"Pin number",
            "name":"Area name",
            "node":"Junkiri node name",
            "alive":"String: Junkiri alive state (0 or 1)",
            "state_": "Integer: Pin state 0 or 1"
          },
          ...
        ]
      },
      ...
    }
  },
  "floor-2": {
    ...
  },
  ...
}
```

Example
```json
{
  "second-floor":{
    "area":{
      "meeting-room":{
        "switch":[
          {
            "pin":"2",
            "name":"Kalinchowk",
            "node":"junkiri-n1",
            "alive":"1",
            "state_":1
          },
          {
            "pin":"3",
            "name":"Mankamana",
            "node":"junkiri-n1",
            "alive":"1",
            "state_":0
          }
        ],
        "name":"Meeting room"
      },
      "tudikhel":{
        "switch":[
          {
            "pin":"0",
            "name":"Tube light 1",
            "node":"junkiri-n1",
            "alive":"1",
            "state_":0
          },
          {
            "pin":"1",
            "name":"Tube light 2",
            "node":"junkiri-n1",
            "alive":"1",
            "state_":0
          }
        ],
        "name":"Tudikhel"
      },
      "designer-area":{
        "switch":[
          {
            "pin":"4",
            "name":"Tube light 1",
            "node":"junkiri-n1",
            "alive":"1",
            "state_":0
          },
          {
            "pin":"5",
            "name":"Tube light 2",
            "node":"junkiri-n1",
            "alive":"1",
            "state_":0
          }
        ],
        "name":"Designer area"
      },
      "developer-area":{
        "switch":[
          {
            "pin":"6",
            "name":"Tube light 1",
            "node":"junkiri-n1",
            "alive":"1",
            "state_":0
          },
          {
            "pin":"7",
            "name":"Tube light 2",
            "node":"junkiri-n1",
            "alive":"1",
            "state_":0
          }
        ],
        "name":"Developer area"
      }
    },
    "name":"Second floor"
  }
}
```
### updateSwitch
Format
```
{
  "pin":"2",
  "node":"Junkiri node name",
  "state_": "Integer: Pin state 0 or 1"
}

```
Example
```js
{
  "pin":"Pin number",
  "node":"junkiri-n1",
  "state_":false
}
```

### nodeConnected
Format 
```
{
  "node":"Junkiri node name"
}
```
Example
```js
{
  "node":"junkiri-n1"
}
```

### nodeDisconnected
Format 
```
{
  "node":"Junkiri node name"
}
```
Example
```js
{
  "node":"junkiri-n1"
}
```