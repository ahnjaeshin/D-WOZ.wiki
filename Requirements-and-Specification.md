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
연구는 controlled, restriction이 있어야 한다 => 특정 flow를 따름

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



## Pages
### landing page (/landing)
brief instruction about this service
can sign up, sign in or enter magic code for starting experiments

### Experiments page (/experiments)
one experiment can contain multiple agents
have sidebar : show experiment list
can create new experiment or launch test of existing one

### Build page (/experiments/:id/build)
build new experiment, consists of steps
1. what the user should input (user info) forms
2. make flow => drag and drop to connect `bubbles`
3. what to do after experiment
4. experiment guidelines
5. ???

press create

### test launch
#### wizard 
=> input experiment info (number, date, etc...)
wait for user to connect (waiting..)
connect 후 monitor, can interrupt

### user
 press experiment start
 do as it says




## experiments
use 3d printed, voice interaction agent like case or smartphone, another notebook, any device

## test
use RESTful HTTP server communication
future work : can handle multiple tests at once, every time someone connect to same magic link, monitor is shown with grid

## 개발
front end - angular  
backend - django  
css framework : [PrimeNG](https://www.primefaces.org/primeng/#/)