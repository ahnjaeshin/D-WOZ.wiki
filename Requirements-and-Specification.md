# Core concepts
## HRI research guidelines

need...  
Specified User instruction  
Specified behavior hypothesis  
Specified robot behavior  

criteria

1. Possible to simulate the future system, given human limitations.  
2. Possible to specify the future system’s behavior.
3. Constrained Wizard recognition ability. => control what the wizard could recognize during the interaction
4. Constrained Wizard production ability and Wizard errors. => must contain error tests
5. Provided training to Wizards.
6. Possible to make the simulation convincing.
7. controlled Wizard recognition and production errors

## overall service

must contain
1. sign_up, management of experiments
2. design an experiment
3. launch test & monitor (test to user can run on different device with special code)
   * test: user fill out form (his/her info), listen & look at instructions and clear scenario. 
           then does interaction => finished 
   * monitor : see trigger, action, behavior in manner of history, latest user trigger or behavior is shown and user can interrupt by pressing button. and can edit machine response in-place. if exception happens, modal appears. wizard see possible responses and guidelines etc....
4. analysis : report containing result of experiments

## bubbles(가명, busywrite의 bubble 응용)
### instruction
### scenario
### trigger
=> a user's input that invokes a machine action
usually a start of conversation
trigger can lead to one action
can happen anytime => make branch
### action
an act done by robot
every action expects an user behavior
one action can lead to several behavior
### behavior(hypothesis)
=> a user's response to an action
### end



