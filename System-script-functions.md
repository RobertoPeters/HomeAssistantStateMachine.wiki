# System script functions

You can write javascript code, but some methods are added to interact with the state transition diagram software running the javascriopt engine.
(more comments to the functions will be added later)

```
log = function(data) {
  return system.log(data);
}

gotoState = function(state) {
  return system.gotoState(state);
}

getCurrentState = function() {
  return system.getCurrentState();
}
                
getValue = function(name) {
  return system.getVariableValue(name);
}

createTimer = function(name, seconds) {
  return system.createCountdownTimer(name, seconds);
}

startTimer = createTimer
        
timerExpired = function(name) {
  return system.countdownTimerExpired(name);
}

createGlobalVariable = function(name) {
  //e.g. createGlobalVariable('test'); this will create a persistant variable accessible from any state machine
  return system.createGlobalVariable(name);
}
        
setGlobalVariable = function(name, newValue) {
   //e.g. setGlobalVariable('test', 10); update the value of the given (global) variable
   return system.setGlobalVariable(name, newValue);
}
        
getGlobalVariable = function(name) {
   //e.g. getGlobalVariable('test'); get the value of the given (global) variable
   return system.getGlobalVariable(name);
}

createVariable = function(name) {
   //e.g. createVariable('test'); this will create a persistant variable accessible from current state machine
   return system.createVariable(name);
}

setVariable = function(name, newValue) {
   //e.g. setVariable('test', 10); update the value of the given (state machine) variable
   return system.setVariable(name, newValue);
}

getVariable = function(name) {
   //e.g. getVariable('test'); get the value of the given (state machine) variable
   return system.getVariable(name);
}
        
createHAVariable = function(clientname, name, entityId) {
   //e.g. createHAVariable(null, 'kitchenLight', 'light.my_light');
   return system.createHAVariable(clientname, name, entityId);
}

getHAVariable = function(clientname, name) {
   //e.g. getHAVariable(clientname, 'test'); get the value of the given (HA) variable
   return system.getHAVariable(clientname, name);
}
 
setHAStateChanged = function(clientname, name, functionRef) {
   //e.g. setHAStateChanged(null, 'kitchenLight', function(data) { log(data) });
   return system.setHAStateChanged(clientname, name, functionRef);
}
                
haClientCallService = function(clientname, name, service, data) {
   //e.g. haClientCallService(null, 'light', 'turn_on', { "entity_id": "light.my_light", "brightness_pct": 20});
   return system.haClientCallService(clientname, name, service, data);
}
        
haClientCallServiceForEntities = function(clientname, name, service, entityIds) {
   //e.g. haClientCallServiceForEntities(null, 'light', 'toggle', ["light.my_light1", "light.my_light2"]);
   return system.haClientCallServiceForEntities(clientname, name, service, entityIds);
}
```