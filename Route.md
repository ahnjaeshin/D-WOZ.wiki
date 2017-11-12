## landing (default page)
`/landing` : [[LandingComponent]]  
=> /test  
=> /signin  
=> /experiment (if login login needed)  

## experiments  
`/experiments` : [[ExperimentListComponent]]  
=> see experiment detail  
=> create new experiment  
=> see agents list

`/experiments/create` : [[ExperimentCreateComponent]]  
`/experiments/:id` : [[ExperimentDetailComponent]]  
=> can edit experiments  
`/experiments/:id/analysis` : [[ExperimentAnalysisComponent]]  
`/experiments/:id/edit` : [[ExperimentEditComponent]]  
`/experiments/:id/test` : [[ExperimentTestComponent]]  
=> create new test instance with code  

## agents  
`/agents` : [[AgentListComponent]]  
`/agents/:id` : [[AgentDetailComponent]]  
`/agents/:id/edit` : [[AgentEditComponent]]  
`/agents/create` : [[AgentCreateComponent]]  

## tests
`/tests` : [[TestListComponent]]   
`/tests/:code` : [[TestDetailComponent]]  

## signin
`/signin` : [[SigninComponent]]  
`/signup` : [[Signupcomponent]]