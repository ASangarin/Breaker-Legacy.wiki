## Understanding the Configuration:

Breaker reads any _.yml_ file from the `blockconfigs` folder inside the main plugin folder of Breaker. Each _.yml_ file can contain any amount of block configurations.

Example structure of a Breaker config file:
```YML
#example structure of each breaker entry
DATABASE-NAME: #please refer to systems
  max-hardness: 50
  min-hardness: 10
  states: #please refer to states
    statename1:
      stateargs1: “example”
    statename2:
      stateargs2: “example”
  triggers: #please refer to triggers
    on-mine:
      triggername1:
        triggerargs1: “example”
      triggername2:
        triggerargs2: “example”
```

## Break Systems
## Break States
## Break Triggers