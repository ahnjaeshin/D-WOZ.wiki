json format of one agent
```
body: {
  id: number,
  name: string,
  triggers: [
    { trigger: string, dialog: number }, { ... }      
  ],
  dialogs: [
    { action: string, behaviors: number }, { ... }
  ],
  behaviors: [
    { behavior: string, next_dialog: number }, { ... }
  ],
  explanation: string
}
```